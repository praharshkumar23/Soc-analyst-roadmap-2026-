# Project 11: AWS CloudTrail and GuardDuty Investigation

**Level:** Intermediate–Advanced  
**Focus:** IAM, CloudTrail API activity and GuardDuty findings.

## Objective
Investigate a simulated AWS identity or resource alert using audit evidence. This project does not require offensive activity.

## Requirements
- Dedicated AWS learning account.
- MFA enabled on root and administrative identities.
- Least-privilege lab role.
- CloudTrail enabled.
- Optional GuardDuty and Security Hub after checking current pricing.

## Tasks
1. Review CloudTrail event history and identify normal API activity.
2. Identify the principal, assumed role or session behind an event.
3. Review source IP, user agent, region, event time, API action and resource.
4. Review a safe lab IAM role or policy change.
5. Review a documented or lab GuardDuty finding.
6. Correlate identity activity with resource and network context.
7. Write a scope and impact assessment.
8. Recommend containment without automatically disabling identities or deleting resources.

## Investigation questions
- Was the principal a human, workload or assumed role?
- Was the session expected?
- Was the API call successful?
- Did it modify IAM, logging, network or storage controls?
- Which resources could the changed permissions access?
- What evidence would you need before declaring compromise?

## Deliverables
- Event timeline.
- Evidence table with CloudTrail event references.
- IAM permission review.
- Scope and impact assessment.
- Containment recommendation.
- Cost and resource cleanup confirmation.

## Safety
Do not create public buckets, expose credentials or run destructive actions. Use synthetic data and a disposable learning account.

---

# Detailed Step-by-Step Execution Plan

This section takes you from a secured AWS learning account to CloudTrail investigation, GuardDuty finding review, a repeatable search process and an incident report.

## Project architecture

~~~text
                  AWS Learning Account
                           |
            +--------------+--------------+
            |                             |
         IAM users / roles              Test resources
            |                         S3 bucket / IAM role
            |                             |
            +-------------+---------------+
                          |
                    AWS CloudTrail
                  Management events
                          |
              +-----------+-----------+
              |                       |
         Event History             Trail to S3
              |                       |
              +-----------+-----------+
                          |
                      SOC Analyst
                          |
                     GuardDuty
                  Finding investigation
~~~

CloudTrail and GuardDuty answer different questions:
- CloudTrail records account and API activity. It helps answer who performed an action, what action occurred and which resource was involved.
- GuardDuty analyses supported data sources and generates findings for potentially malicious or unexpected activity.
- A GuardDuty finding is a lead for investigation. Review its details and correlate it with CloudTrail and other evidence.

## Prerequisites and cost controls

| Requirement | Purpose | Notes |
|---|---|---|
| Dedicated AWS learning account | Isolated environment | Do not use a production account |
| Root user MFA | Protect account recovery/control | Do not use root for daily tasks |
| IAM Identity Center or limited lab role | Routine lab access | Use least privilege |
| CloudTrail | Account/API activity | Event History is available by region |
| Private S3 bucket (optional) | Store trail logs | Block public access |
| GuardDuty (optional) | Threat findings | Check current regional pricing |
| AWS CLI (optional) | Query and export events | Use a named profile or approved role |

Before starting:
1. Enable MFA on the root user.
2. Do not create long-lived access keys for the root user.
3. Use a dedicated test identity with only the permissions needed for the lab.
4. Create a budget alert if supported by your account.
5. Choose one AWS Region and record it in your notes.
6. Review current CloudTrail, S3, GuardDuty and data-event pricing.
7. Never commit access keys, secret keys, session tokens or account identifiers to GitHub.

## Week 0 — Secure and identify the AWS lab account

### Day 1: Confirm the account and active identity

Sign in to the AWS Management Console using your dedicated lab identity.

If AWS CLI is installed and configured with a named profile, verify which account and identity the commands will use:

~~~bash
aws sts get-caller-identity --profile soc-lab
~~~

The response includes the account and ARN for the caller. Confirm that this is the learning account before running any lab command.

Check the active Region:

~~~bash
aws configure get region --profile soc-lab
~~~

If the Region is empty, set the intended lab Region in your CLI profile or provide it explicitly with the commands.

### Day 2: Review IAM access

1. Open IAM in the AWS console.
2. Identify the lab role or user you are using.
3. Review attached policies and permissions.
4. Confirm that the identity has only the permissions needed for CloudTrail, GuardDuty and the small test resource.
5. Avoid AdministratorAccess unless the exercise genuinely requires it and you understand the impact.
6. Record the role name and permission scope in your private notes. Redact account IDs before publishing.

Use IAM Access Analyzer or the IAM policy simulator as an additional check when available.

## Week 1 — CloudTrail setup and event collection

### Day 3: Understand Event History

CloudTrail Event History is available by default. It provides a searchable view of the last 90 days of management events for the current AWS Region.

1. Open the CloudTrail console.
2. Confirm that the selected Region is the Region recorded in your notes.
3. Open **Event history**.
4. Review the recent events.
5. Filter by an event name such as **ConsoleLogin**.
6. Open one event and inspect the event record.
7. Record the event time, event source, event name, AWS Region, source IP, user agent and user identity.

**Important limitation:** Event History shows management events. It does not show S3 object-level data events or every data-plane action. To record data events or keep an ongoing log archive, configure a trail or event data store with the required event selectors. Some data-event collection can incur charges.

### Day 4: Create a CloudTrail trail for ongoing lab records (optional but recommended)

If you want a persistent record beyond Event History:

1. Create a dedicated S3 bucket for the lab trail.
2. Keep S3 Block Public Access enabled.
3. Do not enable public access or publish the bucket policy.
4. Open CloudTrail → **Trails** → **Create trail**.
5. Give the trail a name such as **soc-lab-trail**.
6. Choose the private S3 bucket created for this lab.
7. Decide whether to apply the trail to one Region or multiple Regions. For a simple lab, one Region is easier to control; a multi-Region trail gives broader coverage but should be understood before enabling.
8. Enable management events and select the read/write activity needed for the exercise.
9. Do not enable high-volume data events unless you have a specific test need and have checked pricing.
10. Save the trail.
11. Generate a harmless lab event, such as updating a tag on a test resource.
12. Confirm that the trail is logging and that log files arrive in the configured S3 location.

A trail is separate from Event History. Keep the Event History limitation in your report so you do not claim that it includes S3 object reads or writes when data events have not been configured.

### Day 5: Inspect the CloudTrail event structure

Open an event and inspect these fields:

| Field | What it tells you |
|---|---|
| eventTime | When the API action happened |
| eventSource | AWS service that received the request |
| eventName | API action, such as CreateBucket |
| awsRegion | Region where the event was recorded |
| sourceIPAddress | Source address associated with the request |
| userAgent | Console, CLI, SDK or other client context |
| userIdentity | Identity type, ARN, session and principal details |
| requestParameters | Requested action parameters, when recorded |
| responseElements | Response details, when recorded |
| errorCode / errorMessage | Why the request failed, if it failed |
| resources | Resource references associated with the event, when available |

A field may be absent or redacted depending on the event. Do not assume every CloudTrail event has the same structure.

## Week 2 — Generate known activity and investigate it

### Day 6–7: Create a harmless test resource change

Use only the lab account and a private test resource.

Example exercise:
1. Create a private S3 bucket with a globally unique name.
2. Keep Block Public Access enabled.
3. Add a harmless tag such as Purpose=SOC-Lab.
4. Open CloudTrail Event History.
5. Search for the relevant event names, such as CreateBucket or PutBucketTagging.
6. Open the event and record the actor, source IP, user agent, time, Region and resource.
7. Remove the test resource when the exercise is complete.

Do not upload personal or business files. Do not make the bucket public.

### Day 8: Review identity and role activity

Search Event History for identity-related actions such as:
- CreateUser.
- CreateRole.
- AttachRolePolicy.
- DetachRolePolicy.
- PutRolePolicy.
- CreateAccessKey.
- DeleteAccessKey.

The exact event names depend on the API operation. Filter by the event source **iam.amazonaws.com** where supported.

For each event, ask:
- Which principal made the change?
- Was the action performed through the console, CLI or SDK?
- Was a role, user, policy or key created or modified?
- Was the change expected?
- Did the change increase privileges?
- What other events followed?

Do not create an access key just to practise access-key handling. Use an existing test role or documented sample event instead.

### Day 9: Use the AWS CLI to look up management events

Example: find recent ConsoleLogin events:

~~~bash
aws cloudtrail lookup-events   --lookup-attributes AttributeKey=EventName,AttributeValue=ConsoleLogin   --max-results 20   --region <your-region>   --profile soc-lab
~~~

Example: find recent role-creation events:

~~~bash
aws cloudtrail lookup-events   --lookup-attributes AttributeKey=EventName,AttributeValue=CreateRole   --max-results 20   --region <your-region>   --profile soc-lab
~~~

Replace the Region placeholder with the Region where the activity occurred. Event History filters have limitations: use the console or the current AWS documentation to understand the available filter attributes and time range.

### Day 10: Understand CloudTrail event identity

When reviewing a CloudTrail event, do not stop at the display name. Inspect the userIdentity object.

Check:
- Type: IAMUser, AssumedRole, Root or another identity type.
- ARN: identity or role session.
- Principal ID: principal identifier, when present.
- Session context: role session and MFA context, when present.
- Source IP and user agent.
- Whether the action was successful.

An assumed role session may represent a human, workload or federated session. Follow the role and session context before deciding who was responsible.

## Week 3 — Enable and investigate GuardDuty

### Day 11: Enable GuardDuty in the lab Region

1. Open the GuardDuty console.
2. Confirm that you are in the lab Region.
3. Enable GuardDuty if it is not already enabled.
4. Review the service's data-source and pricing information.
5. Open the Findings page.
6. Review the finding structure and severity fields.

GuardDuty is Region-specific in how findings and detectors are configured. If you use more than one Region, check each Region separately.

### Day 12: Generate GuardDuty sample findings

For a safe learning exercise, use the built-in sample findings:

1. In GuardDuty, open **Settings**.
2. Find **Sample findings**.
3. Select **Generate sample findings**.
4. Open the Findings page.
5. Identify entries with the **[SAMPLE]** prefix.
6. Open one finding and review its type, severity, resource, Region, timestamps and additional information.

**Do not report a sample finding as a real attack.** These are generated examples with placeholder values. The finding JSON identifies sample findings with sample=true in the additionalInfo section. They are useful for learning the interface and testing a workflow, not proof that an attack occurred in your account.

### Day 13: Investigate a GuardDuty finding

For each sample finding:

1. Read the finding title and type.
2. Identify the affected resource, such as an EC2 instance, IAM identity or S3 resource.
3. Review the severity and description.
4. Check the Region and account context.
5. Review the resource details and any related identity.
6. Check whether the finding is marked as a sample.
7. Identify which CloudTrail events would help validate similar activity in a real incident.
8. Write the next investigation steps without claiming that the sample is a confirmed compromise.

If you later run a controlled simulated activity in a dedicated account, distinguish that evidence from GuardDuty placeholder samples in the report.

## Week 4 — Build a cloud investigation

### Day 14–16: Scenario — Unexpected identity activity

**Scenario:** An alert reports an unexpected API activity sequence. A role or policy was changed, and a new resource was created shortly afterward.

Investigation steps:

1. Identify the principal in each CloudTrail event.
2. Confirm that the events belong to the same Region and account.
3. Compare eventTime, eventName and eventSource.
4. Review sourceIPAddress and userAgent.
5. Inspect requestParameters and responseElements where available.
6. Determine whether the action succeeded or failed.
7. Review the role or policy change to understand what permissions were added or removed.
8. Check whether CloudTrail logging remained enabled.
9. Review GuardDuty findings for related resource or identity context.
10. Decide whether the activity is expected, suspicious or inconclusive.

Do not infer that two events belong to the same attacker only because they occurred close together. Correlate identity, session, source, resource and timeline.

### Day 17–18: Create an investigation checklist

For an IAM or CloudTrail alert, use this sequence:

- Identity: who made the request?
- Session: was it a role, federated session, IAM user or service?
- Action: what API call was performed?
- Result: did it succeed?
- Source: where did the request originate?
- Resource: what was created, changed or accessed?
- Permission impact: did access increase?
- Logging: is the relevant activity actually being collected?
- Scope: are there related actions in other Regions or services?
- Response: what should be contained and who must approve it?

## Week 5 — Optional SIEM and response integration

### Day 19–21: Send cloud findings into a monitoring workflow

This is an extension, not a prerequisite for the CloudTrail investigation.

Possible next steps:
1. Deliver GuardDuty findings to EventBridge using a supported integration.
2. Forward selected events to a SIEM or case-management tool.
3. Parse the finding title, type, severity, resource, Region and timestamp.
4. Enrich the case with related CloudTrail records.
5. Create a case and notify the analyst.
6. Keep containment actions approval-gated.

Do not automatically disable identities or delete resources from a learning workflow. First prove that detection, enrichment and case creation work correctly.

## Report template

Save as reports/aws-cloudtrail-investigation.md:

~~~markdown
# AWS Cloud Investigation Report

## Incident details
- Case ID:
- Date/time and time zone:
- AWS account (redacted):
- Region:
- Analyst:

## Alert details
- GuardDuty finding type:
- Severity:
- Sample finding?:
- Affected resource:
- Initial hypothesis:

## CloudTrail evidence
| Time | Event source | Event name | Principal | Source IP | Region | Result |
|---|---|---|---|---|---|---|

## Investigation
- Identity and session:
- API actions:
- Resource changes:
- Permission impact:
- Related GuardDuty findings:
- Logging coverage and gaps:

## Assessment
- Classification:
- Confidence:
- Scope:
- Business impact:
- Unknowns:

## Recommended response
- Immediate action:
- Approval required:
- Additional hunting:
- Recovery / validation:
~~~

## Evidence to capture

- [ ] MFA enabled and lab identity confirmed.
- [ ] AWS Region and account context recorded privately.
- [ ] CloudTrail Event History screenshot with account identifiers redacted.
- [ ] One CloudTrail event record analysed.
- [ ] One harmless lab resource change and matching CloudTrail event.
- [ ] GuardDuty enabled in the lab Region.
- [ ] GuardDuty [SAMPLE] finding clearly labelled as sample.
- [ ] Investigation table and timeline.
- [ ] Report with limitations and response recommendations.
- [ ] Resources removed and billing checked.

## Common problems and fixes

| Problem | What to check |
|---|---|
| No event appears | Confirm Region, time range and that the action is a recorded management event |
| Cannot find S3 object access | Event History does not show data events; configure the required data-event collection and review cost |
| GuardDuty has no findings | Confirm the correct Region and detector; use sample findings for a safe interface exercise |
| CLI returns access denied | Check active profile, caller identity and least-privilege permissions |
| Event shows assumed role | Inspect userIdentity and session context rather than treating the role name as the human user |
| Sample finding looks real | Check the [SAMPLE] prefix and sample=true value; do not report it as an actual incident |

## Interview talking points

**What is the difference between CloudTrail and GuardDuty?**  
CloudTrail records API and account activity. GuardDuty analyses supported telemetry and produces findings about potentially malicious or unexpected activity. I use CloudTrail to investigate the actions behind a finding.

**Does CloudTrail Event History show all S3 object access?**  
No. Event History shows management events for the past 90 days in the current Region. S3 object-level data events require the relevant data-event collection to be configured.

**What does an assumed role mean?**  
It means a principal obtained temporary credentials for a role. I would inspect the session context and source identity before attributing the action to a human or workload.

**Can a GuardDuty sample finding prove compromise?**  
No. Sample findings are placeholders for testing and learning. They must be labelled as samples.

## Skills developed checklist

- [ ] Secured a dedicated AWS learning account.
- [ ] Verified the active identity and Region.
- [ ] Used CloudTrail Event History.
- [ ] Explained management events versus data events.
- [ ] Created and inspected a private lab resource.
- [ ] Analysed userIdentity, eventName, sourceIPAddress and resource fields.
- [ ] Enabled GuardDuty and generated sample findings.
- [ ] Distinguished sample findings from real findings.
- [ ] Built an investigation timeline and report.
- [ ] Cleaned up lab resources and reviewed billing.

## Next steps

1. Compare AWS IAM and CloudTrail with the Entra and Azure Activity work in Project 10.
2. Connect selected cloud events to the SIEM in your existing SOC lab.
3. Use Project 12 to build an AI assistant that summarises these synthetic findings with evidence references.

**Estimated effort:** 15–25 hours for Event History, GuardDuty and reporting; allow additional time for trail storage and SIEM integration.  
**Portfolio output:** CloudTrail event analysis, GuardDuty sample investigation, a timeline, a report and a cleanup record.

## Official documentation

- [CloudTrail Event History](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)
- [How CloudTrail works](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/how-cloudtrail-works.html)
- [Getting started with GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_settingup.html)
- [Generate GuardDuty sample findings](https://docs.aws.amazon.com/guardduty/latest/ug/sample_findings.html)
- [GuardDuty finding details](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings.html)
