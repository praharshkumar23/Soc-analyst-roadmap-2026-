# Cloud SOC Learning Guide — Azure and AWS

Cloud security is part of modern SOC work. Analysts need to understand who accessed a cloud resource, what action they performed, where the request came from and whether the activity was expected.

This guide connects cloud logging to the existing SIEM and incident-response material.

## 1. Learn cloud basics

Understand these terms first:
- Tenant, account, subscription, project and region.
- Identity and Access Management (IAM).
- User, group, role, policy and service principal.
- Control plane vs data plane.
- Virtual network, subnet, route, firewall and security group.
- Object storage, encryption, key management and secrets.
- Shared-responsibility model.

The cloud provider secures parts of the platform. Customers remain responsible for their identities, configurations, data and workloads according to the service model.

## 2. Azure path

Learn these data sources:

| Source | What it records | SOC questions |
|---|---|---|
| Entra sign-in logs | Authentication activity | Who signed in, from where and with what result? |
| Entra audit logs | Directory and identity changes | Who changed a user, role or application? |
| Azure Activity Log | Azure resource control-plane operations | Who created, changed or deleted a resource? |
| Log Analytics | Workspace for collected logs | Are the required tables populated? |
| Microsoft Sentinel | SIEM analytics and incident workflow | Can you correlate cloud and endpoint activity? |
| Defender for Cloud | Cloud security findings and posture | Which configuration or workload needs review? |

Practice order:
1. Use a dedicated learning subscription.
2. Enable MFA and create a least-privilege lab identity.
3. Review Entra sign-in and audit logs.
4. Review Azure Activity Log for a test resource operation.
5. Send selected logs to Log Analytics.
6. Confirm the table schema before writing KQL.
7. Connect the relevant sources to Sentinel where available.
8. Write an investigation note with actor, action, resource, source and time.

Starter KQL (verify the schema in your workspace):

~~~kusto
SigninLogs
| where TimeGenerated > ago(24h)
| project TimeGenerated, UserPrincipalName, IPAddress,
          AppDisplayName, ResultType, ConditionalAccessStatus
| order by TimeGenerated desc
~~~

## 3. AWS path

Learn these services:

| Source | What it records | SOC questions |
|---|---|---|
| IAM | Users, roles and policies | Which identity had permission to act? |
| CloudTrail | API activity | Which principal called which API and when? |
| GuardDuty | Threat findings | What resource or identity is involved? |
| Security Hub | Security findings | What findings need investigation? |
| AWS Config | Resource configuration history | What changed and when? |
| VPC Flow Logs | Network flow metadata | Which resources communicated? |
| S3 logging / data events | Storage access when configured | Who accessed or changed an object? |

Practice order:
1. Use a dedicated learning account and enable MFA on the root user.
2. Avoid using root for everyday tasks.
3. Create a least-privilege lab role.
4. Review CloudTrail event history.
5. Identify the principal, source IP, user agent, region, API action and resource.
6. Review a documented or lab GuardDuty finding.
7. Correlate cloud events with endpoint and SIEM data.
8. Remove lab resources and check billing.

Some AWS data events and security services require additional configuration and may incur charges. Check current provider documentation and pricing.

## 4. Cloud SOC scenarios

Investigate these one at a time:
- Unusual sign-in followed by an unexpected role assignment.
- Access key used from an unfamiliar source or region.
- Security group rule opened more broadly than expected.
- Storage made public or permissions widened.
- Audit logging disabled or changed.
- New compute resource created outside the normal pattern.
- Service principal or OAuth application granted excessive permissions.
- API activity followed by access to sensitive data.

For each event ask: who acted, what action occurred, which resource changed, where it came from, when it happened, whether it succeeded and what evidence shows impact.

## 5. Connect cloud logs to the SIEM

Cloud alerts become more useful when correlated with identity, endpoint and network evidence.

Example:
1. Entra or AWS identity log shows unusual authentication.
2. Audit log shows a role or permission change.
3. Resource log shows access to a sensitive storage location.
4. Endpoint or proxy data shows related user activity.
5. The analyst builds one timeline and scopes the impact.

See the [SIEM Tools Lab Guide](SIEM-TOOLS-LAB-GUIDE.md) and [Project 10](Projects/Project-10-Azure-and-Sentinel-Cloud-Monitoring.md) / [Project 11](Projects/Project-11-AWS-CloudTrail-and-GuardDuty-Investigation.md).

## 6. Cloud safety and costs

- Use a dedicated learning account or subscription.
- Enable MFA and least-privilege access.
- Read current pricing before enabling logging, Sentinel, GuardDuty, Security Hub or data retention.
- Set budget alerts where available.
- Keep storage private unless a controlled exercise requires otherwise.
- Do not put access keys, tokens, tenant IDs or sensitive logs in GitHub.
- Remove resources after the lab and confirm that billable resources have been removed.

## 7. Portfolio evidence

Save a redacted architecture diagram, enabled log-source list, query, timeline, evidence table, findings, limitations, containment recommendation and cleanup notes.

## Official documentation

- [Microsoft Entra](https://learn.microsoft.com/entra/)
- [Microsoft Sentinel](https://learn.microsoft.com/azure/sentinel/)
- [Azure security](https://learn.microsoft.com/azure/security/)
- [AWS Security](https://docs.aws.amazon.com/security/)
- [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/)
- [Amazon GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/)
