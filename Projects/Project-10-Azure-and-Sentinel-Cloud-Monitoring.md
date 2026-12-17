# Project 10: Azure and Microsoft Sentinel Cloud Monitoring

**Level:** Intermediate  
**Focus:** Entra ID sign-ins, Azure Activity Log, Log Analytics and Sentinel investigations.

## Objective
Learn how Azure identity and resource activity is recorded and how a SOC analyst can investigate it.

## Requirements
- Dedicated Azure learning subscription or approved training environment.
- MFA and least-privilege test identity.
- Log Analytics workspace.
- Microsoft Sentinel where available.
- Review current pricing before enabling services.

## Tasks
1. Review Entra ID sign-in logs and identify the user, application, source IP and result.
2. Review Entra audit logs for identity or role changes.
3. Review Azure Activity Log for a resource operation.
4. Send selected logs to Log Analytics.
5. Confirm which tables and fields are actually available.
6. Run a basic KQL search over sign-in activity.
7. Create a saved query or analytics rule using lab data.
8. Investigate a simulated suspicious sign-in followed by a resource change.
9. Write a timeline and recommend containment.

## Starter KQL
~~~kusto
SigninLogs
| where TimeGenerated > ago(24h)
| project TimeGenerated, UserPrincipalName, IPAddress,
          AppDisplayName, ResultType, ConditionalAccessStatus
| order by TimeGenerated desc
~~~
Verify the table schema and field types in your own workspace. Connector coverage and retention depend on configuration.

## Investigation questions
- Was the sign-in expected for the user and device?
- Was MFA required and what was the result?
- Which identity performed the resource operation?
- What resource changed and was the action successful?
- Did the change increase access or expose data?
- What evidence is needed before declaring compromise?

## Deliverables
- Redacted architecture diagram.
- List of enabled data sources.
- KQL query and explanation.
- Investigation timeline.
- Detection logic and false-positive notes.
- Findings, limitations and cleanup confirmation.

## Safety
Use test resources and identities. Keep access keys and secrets out of scripts and GitHub. Remove resources and review billing after the exercise.

---

# Detailed Step-by-Step Execution Plan

This expanded plan shows how to create the Azure lab, connect identity and resource logs, write KQL searches, investigate a controlled scenario, build a simple detection and document the result.

## Project architecture

~~~text
                Microsoft Entra ID
             Sign-in logs | Audit logs
                       |
                       v
              Log Analytics Workspace
                       ^
                       |
             Azure Activity Log
                       |
                       v
               Microsoft Sentinel
            Analytics | Hunting | Incidents
                       |
                       v
                  SOC Analyst
         Validate → Investigate → Escalate
~~~

Keep the lab small. The purpose is to understand cloud telemetry and investigation, not to deploy a production cloud environment.

## Prerequisites

| Requirement | Purpose | Notes |
|---|---|---|
| Azure subscription | Create the lab resource group and services | Dedicated learning subscription preferred |
| Entra ID test account | Generate test sign-in and audit activity | Do not use a production admin account |
| Log Analytics workspace | Store selected logs for KQL searches | Review retention and ingestion costs |
| Microsoft Sentinel | SIEM analytics and incident workflow | Enable on the lab workspace |
| MFA | Protect the lab identity | Enable before creating resources |
| Budget/cost review | Avoid unexpected charges | Check current regional pricing |

Before starting:
1. Use a dedicated learning subscription or approved sandbox.
2. Enable MFA on the account used to administer the lab.
3. Do not use a production Global Administrator account for routine activity.
4. Review current Azure Monitor and Sentinel pricing, retention and regional availability.
5. Record resource names and region in your notes.
6. Never publish tenant IDs, subscription IDs, email addresses or screenshots containing account details.

## Week 0 — Create the cloud lab

### Day 1: Create a Resource Group

1. Sign in to the Azure portal.
2. Open **Resource groups**.
3. Select **Create**.
4. Choose the lab subscription and a region supported by the services you plan to use.
5. Name the group **rg-soc-lab**.
6. Add a tag such as **Purpose = SOC-Learning**.
7. Review and create the resource group.

Keep lab resources in this group where possible. It makes cost tracking and cleanup easier.

### Day 2: Create a Log Analytics Workspace

1. Search for **Log Analytics workspaces** in the Azure portal.
2. Select **Create**.
3. Select the lab subscription and **rg-soc-lab**.
4. Name it **law-soc-lab**.
5. Choose a region compatible with your Sentinel workspace.
6. Review pricing and retention settings before creating it.
7. Open the workspace and select **Logs**.
8. Confirm that the Logs interface opens.

At this stage, the workspace may not contain Entra or Azure activity tables. A table appears only after the relevant data source has been connected and events have been ingested.

### Day 3: Enable Microsoft Sentinel

1. Search for **Microsoft Sentinel**.
2. Select **Create** or **Add**.
3. Choose the **law-soc-lab** workspace.
4. Follow the workspace onboarding process.
5. Open Sentinel and confirm that the workspace is listed.

Sentinel and Log Analytics ingestion/retention can incur charges. Check current pricing for the selected region and data volume before leaving the lab running.

## Week 1 — Connect identity and Azure activity logs

### Day 4–5: Connect Microsoft Entra ID logs

1. In Microsoft Sentinel, open **Content hub** or **Data connectors**, depending on the current portal experience.
2. Find the **Microsoft Entra ID** connector.
3. Open its connector page.
4. Check the permission requirements shown by Microsoft. The connector documentation describes the required workspace and Entra roles.
5. Connect the **Sign-in logs** and **Audit logs** required for this exercise.
6. Wait for new test events to arrive.
7. Open Logs and confirm that the **SigninLogs** and **AuditLogs** tables are populated.

The Entra connector documentation lists SigninLogs and AuditLogs as the main tables for sign-in and directory audit activity. Additional identity log types can be connected depending on configuration and licensing.

**Important:** do not assume historical sign-in records automatically appear. Data collection follows the connector and diagnostic settings you configure.

### Day 6: Connect Azure Activity Log

Azure Activity Log records management-plane operations on Azure resources. It is different from Entra sign-in activity.

1. Open the lab subscription's **Activity log**.
2. Confirm that normal resource operations are visible.
3. Configure the supported export/diagnostic setting to send the required Activity Log categories to **law-soc-lab**.
4. Select only the categories relevant to the exercise, such as Administrative and Security.
5. Save the setting.
6. Perform one harmless lab resource operation, such as updating a lab resource tag.
7. Wait for ingestion and confirm events appear in the **AzureActivity** table.

If your Sentinel workspace presents a connector-based setup path, follow the current Azure Activity connector instructions for that workspace. Check the actual table schema before building detections.

## Week 2 — KQL investigation practice

### Day 7–8: Query Entra sign-in logs

Start with the last 24 hours:

~~~kusto
SigninLogs
| where TimeGenerated > ago(24h)
| project TimeGenerated,
          UserPrincipalName,
          IPAddress,
          AppDisplayName,
          ResultType,
          ResultDescription,
          ConditionalAccessStatus
| order by TimeGenerated desc
~~~

Check:
- Was the sign-in successful?
- Which application was accessed?
- Which IP address was used?
- Was Conditional Access applied?
- Does the time match the test activity you performed?

A successful sign-in from an unfamiliar IP is not automatically malicious. Compare it with the user's expected location, device, VPN and business context.

### Day 9: Find repeated failures

~~~kusto
SigninLogs
| where TimeGenerated > ago(24h)
| where tostring(ResultType) != "0"
| summarize FailedAttempts=count(),
            TargetUsers=dcount(UserPrincipalName),
            FirstSeen=min(TimeGenerated),
            LastSeen=max(TimeGenerated)
  by IPAddress, bin(TimeGenerated, 15m)
| where FailedAttempts >= 5
| order by FailedAttempts desc
~~~

This is a starting hunt, not a universal production threshold. A shared NAT address, VPN gateway, misconfigured application or automated service can generate repeated failures. Tune it using your environment's baseline.

### Day 10: Review Entra audit activity

~~~kusto
AuditLogs
| where TimeGenerated > ago(7d)
| project TimeGenerated,
          ActivityDisplayName,
          Category,
          Result,
          InitiatedBy,
          TargetResources
| order by TimeGenerated desc
~~~

Look for changes involving:
- User accounts.
- Group membership.
- Role assignments.
- Application consent or service principals.
- Authentication and policy configuration.

For a focused search, first inspect the activity names that actually appear in your tenant. Activity names and nested fields vary by event type.

### Day 11: Review Azure resource operations

~~~kusto
AzureActivity
| where TimeGenerated > ago(7d)
| project TimeGenerated,
          Caller,
          CallerIpAddress,
          OperationNameValue,
          ActivityStatusValue,
          ResourceGroup,
          ResourceId
| order by TimeGenerated desc
~~~

Ask:
- Who performed the operation?
- Which resource was changed?
- Was the operation successful?
- Was the source and time expected?
- Did the change affect identity, network exposure, storage or logging?

If one of the projected columns is not present in your workspace, open the table schema and adjust the query. Connector and data-source configuration determine the fields available.

## Week 3 — Run a controlled investigation

### Day 12–13: Create known-good activity

Use a test identity and lab resources only.

1. Sign in normally with the test account.
2. Review the sign-in event in **SigninLogs**.
3. Create a small test resource in **rg-soc-lab**.
4. Update a harmless tag or description.
5. Review the related **AzureActivity** event.
6. If you need to test a role assignment, grant the test account the **Reader** role only at the lab resource-group scope.
7. Review the corresponding AuditLogs and AzureActivity records where available.
8. Remove the test role assignment when the exercise is complete.

Do not grant a test identity subscription-wide Owner permissions just to generate an event.

### Day 14: Investigate a simulated suspicious sequence

**Scenario:** A test account has several failed sign-ins followed by a successful sign-in. Shortly afterward, a role assignment is created on a lab resource.

Build a timeline:

1. Search SigninLogs for the account and IP.
2. Count the failures and identify the time of the success.
3. Check Conditional Access and available MFA context in the sign-in record.
4. Search AuditLogs for role or group changes.
5. Search AzureActivity for the resource operation.
6. Compare the actor and target identity across the records.
7. Check whether the role assignment was limited to the lab resource group.
8. Decide whether the sequence is expected, suspicious or inconclusive.
9. Record what additional data you would need before declaring compromise.

Do not create a public storage account or weaken a real tenant's security controls to simulate an attack.

## Week 4 — Detection and incident documentation

### Day 15–17: Create a simple analytics rule

Start with a detection idea: several failed sign-ins from one IP across several users in a short time.

Use the failed sign-in query above as a hunting query first. Then:

1. Confirm that the correct events are present.
2. Check whether the same threshold triggers on benign VPN/NAT activity.
3. Add exclusions only when you have evidence for them.
4. Open Sentinel Analytics and create a scheduled rule using the validated query.
5. Choose a test schedule appropriate for the lab.
6. Map entities only when the fields are correct.
7. Test the rule with known lab events.
8. Record expected and actual alert results.

A query that returns rows is not automatically production-ready. A useful detection needs correct data, context, testing and documented limitations.

Record:
- Why the rule exists.
- Data source and required fields.
- Query and time window.
- Test event that should trigger it.
- Benign event that should not trigger it.
- Known gaps and tuning ideas.

### Day 18–20: Incident response workflow

When an alert is generated:

1. Open the incident and identify affected identity, IP and resources.
2. Review underlying events instead of relying only on the alert title.
3. Scope activity across sign-in, audit and Azure Activity records.
4. Identify whether a role or permission change occurred.
5. Recommend containment based on evidence and business impact.
6. Record the action owner and approval requirement.
7. Escalate unclear or high-impact activity.

In a real environment, actions such as disabling an identity or removing a role must follow the organisation's response authority and change process.

## Report template

Save as reports/azure-cloud-identity-investigation.md:

~~~markdown
# Azure / Sentinel Investigation Report

## Incident metadata
- Incident ID:
- Date/time and time zone:
- Subscription/resource group:
- Test identity:
- Analyst:

## Alert summary
- Detection:
- Severity:
- Triggering data source:
- What is known:
- What is unknown:

## Evidence table
| Time | Table | Actor | Source IP | Operation | Result | Resource |
|---|---|---|---|---|---|---|

## Investigation
- Sign-in context:
- MFA / Conditional Access context:
- Entra audit activity:
- Azure resource changes:
- Related endpoint or network evidence:

## Assessment
- Classification:
- Confidence:
- Scope:
- Business impact:
- Evidence gaps:

## Recommended response
- Immediate action:
- Approval required:
- Additional hunting:
- Recovery / validation:
~~~

## Evidence to capture

- [ ] Resource group and workspace names (redact subscription and tenant identifiers).
- [ ] Sentinel workspace onboarding.
- [ ] Entra connector status.
- [ ] SigninLogs and AuditLogs sample queries.
- [ ] AzureActivity sample query and resource operation.
- [ ] KQL searches with output fields visible.
- [ ] One investigated identity/resource sequence.
- [ ] One detection rule or validated hunting query.
- [ ] Incident report.
- [ ] Resource cleanup and cost review.

## Common problems and fixes

| Problem | What to check |
|---|---|
| SigninLogs is empty | Check Entra connector/diagnostic configuration, permissions, selected log types and time range |
| AuditLogs is empty | Confirm audit logs were selected and new activity occurred after connection |
| AzureActivity is empty | Check subscription Activity Log export/connector and selected categories |
| KQL column error | Open table schema and use actual column names and data types |
| No Sentinel incident | A query or hunting result is not automatically an incident; confirm an analytics rule is configured and enabled |
| Unexpected cost | Review ingestion volume, retention, enabled services and diagnostic categories |

## Interview talking points

**What is the difference between Entra sign-in logs and Azure Activity Log?**  
Entra sign-in logs record authentication activity. Azure Activity Log records management-plane operations on Azure resources. They answer different questions and should be correlated during an investigation.

**Why isn't an unfamiliar IP enough to confirm compromise?**  
The user may be using a VPN, mobile network, proxy or shared egress IP. I would correlate device, user, authentication result, MFA context, application and resource activity.

**What would you investigate after a suspicious sign-in?**  
I would check subsequent audit activity, role changes, resource operations and access to sensitive services, then establish the scope and business impact.

## Skills developed checklist

- [ ] Created a dedicated resource group and Log Analytics workspace.
- [ ] Enabled Sentinel in the lab workspace.
- [ ] Connected Entra sign-in and audit logs.
- [ ] Connected Azure Activity Log.
- [ ] Confirmed actual table schemas.
- [ ] Used KQL to investigate sign-ins and resource operations.
- [ ] Built a timeline linking identity and resource activity.
- [ ] Created and tested a hunting query or analytics rule.
- [ ] Wrote an incident report.
- [ ] Removed lab resources and checked billing.

## Next steps

1. Compare the Azure identity investigation with Project 9's on-premises AD events.
2. Complete Project 11 to learn the equivalent identity and API investigation in AWS.
3. Use Project 12 to test whether an AI assistant can summarise this same evidence without inventing facts.

**Estimated effort:** 20–30 hours, excluding data-ingestion and environment setup delays.  
**Portfolio output:** cloud architecture, connector configuration, KQL queries, one incident timeline and a detection test.

## Official documentation

- [Connect Microsoft Entra ID to Microsoft Sentinel](https://learn.microsoft.com/azure/sentinel/connect-azure-active-directory)
- [Microsoft Entra ID data connector](https://learn.microsoft.com/azure/sentinel/data-connectors/microsoft-entra-id)
- [Microsoft Sentinel documentation](https://learn.microsoft.com/azure/sentinel/)
- [Azure Activity Log](https://learn.microsoft.com/azure/azure-monitor/essentials/activity-log)
- [Log Analytics query language](https://learn.microsoft.com/azure/data-explorer/kusto/query/)
