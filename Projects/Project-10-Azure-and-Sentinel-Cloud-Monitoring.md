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
