# Project 9: Active Directory and Identity Monitoring

**Level:** Intermediate  
**Focus:** Active Directory, Windows authentication, privileged group changes and identity investigation.

## Objective
Use an isolated lab domain to understand normal authentication and investigate identity-related events. Use test accounts only.

## Lab setup
- Windows Server evaluation VM configured as a lab domain controller, if available.
- One Windows client joined to the lab domain.
- Windows Event Viewer or your lab SIEM.
- Host-only or internal VM networking.

## Tasks
1. Create a small test domain and test users and groups.
2. Record normal sign-in activity for a standard user and an administrator.
3. Review successful and failed logons.
4. Add a test user to a lab group and identify the actor, target and time.
5. Review account lockouts and service-account activity.
6. Investigate a simulated unusual sign-in.
7. Correlate events before and after the suspicious activity.
8. Write an incident note and identify what should be escalated.

## Useful Windows event references
- 4624 / 4625: successful / failed logon.
- 4648: explicit credentials used.
- 4720: user account created.
- 4728 / 4732: member added to a security group.
- 4740: account locked out.
- 4768 / 4769 / 4771: Kerberos authentication activity.
- 4776: NTLM credential validation.
- 4672: special privileges assigned.

Event availability depends on audit policy and system role. Validate events on your own lab machine.

## Investigation questions
- Which account authenticated?
- Which source workstation or IP was involved?
- Was the logon interactive, network, service or remote?
- Was the group or privilege change approved?
- What happened immediately before and after?
- Is the activity unusual for this account or asset?

## Deliverables
- Lab architecture diagram.
- Audit-policy and event-source notes.
- Normal vs suspicious event table.
- Two investigation notes with evidence and uncertainty.
- One detection idea with expected false positives.
- Short Tier 2 escalation example.

## Safety
Use test identities only. Do not connect the lab domain to a work network or use real credentials. Revert snapshots and remove test users when finished.

---

# Detailed Step-by-Step Execution Plan

The outline above defines the objective and event references. This section walks through the lab build, event generation, investigation, SIEM collection, detection and reporting.

## Project architecture

~~~text
             Host-only / Internal VM Network
                              |
              +---------------+---------------+
              |                               |
       Windows Server VM                Windows Client VM
       SOC-DC01                         SOC-WIN11-01
       Domain Controller                Domain-joined endpoint
       DNS + AD DS                      Test user logons
              |                               |
              +---------------+---------------+
                              |
                    Optional SIEM / Wazuh
                    Windows Security events
~~~

Use a private lab domain. Do not connect it to a work network or a real organisation's domain.

## Prerequisites and preparation

| Component | Purpose | Notes |
|---|---|---|
| Windows Server evaluation VM | Domain Controller | Use a supported evaluation image |
| Windows 10/11 VM | Domain-joined endpoint | Use a separate local lab account |
| Hypervisor | VirtualBox, VMware or Hyper-V | Host-only/internal network |
| Windows Event Viewer | First place to inspect events | Available in Windows |
| Wazuh or Splunk (optional) | Central log collection | Add after local event generation works |
| PowerShell | Setup and event generation | Run administrative commands only on lab VMs |

Before starting:
1. Create both VMs and connect them to the same host-only or internal network.
2. Take a clean snapshot of each VM.
3. Record VM names, private IPs and Windows versions in your lab notes.
4. Do not expose LDAP, Kerberos, SMB or RDP to the public internet.
5. Use unique lab passwords. Do not reuse personal or work credentials.

## Week 0 — Build the Active Directory lab

### Day 1: Prepare the Windows Server VM

1. Rename the server to SOC-DC01.
2. Assign a static private IP address on the isolated lab network.
3. Install the Active Directory Domain Services role.
4. Promote the server to a new lab forest named soclab.local.

Run PowerShell as Administrator:

~~~powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
~~~

Create the lab forest. This promotes the server and restarts it:

~~~powershell
Install-ADDSForest -DomainName "soclab.local" -DomainNetbiosName "SOCLAB" -InstallDNS
~~~

Use a strong Directory Services Restore Mode password when prompted. This is a lab-only domain.

After restart:
- Sign in as the domain administrator.
- Open Server Manager → Tools → Active Directory Users and Computers.
- Confirm that soclab.local is visible.
- Open DNS Manager and confirm that the domain zone exists.
- Set the server's preferred DNS address to its own static IP.

### Day 2: Join the Windows client to the domain

1. Set the client's DNS server to the static IP of SOC-DC01. A domain client must resolve the AD DNS records.
2. Check the network settings and DNS:

~~~powershell
ipconfig /all
nslookup soclab.local
ping SOC-DC01
~~~

A ping reply is not required if ICMP is blocked; confirm that DNS resolves the domain controller.

3. Open System Properties → Computer Name → Change.
4. Select Domain and enter soclab.local.
5. Provide the lab domain administrator credentials.
6. Restart the client.
7. Sign in using a domain test account after creating it.

Alternative PowerShell method (run from an elevated prompt on the client):

~~~powershell
Add-Computer -DomainName "soclab.local" -Credential (Get-Credential "SOCLAB\Administrator") -Restart
~~~

If joining fails, check DNS first. Do not randomly disable firewall controls.

### Day 3: Create test users, OUs and a security group

On the Domain Controller, open PowerShell as an administrator:

~~~powershell
Import-Module ActiveDirectory

New-ADOrganizationalUnit -Name "SOC-Lab" -Path "DC=soclab,DC=local" -ProtectedFromAccidentalDeletion $true

New-ADGroup -Name "SOC-Lab-Helpdesk" -SamAccountName "SOC-Lab-Helpdesk" -GroupScope Global -GroupCategory Security -Path "OU=SOC-Lab,DC=soclab,DC=local"
~~~

Create a test user. Use a lab-only password:

~~~powershell
$LabPassword = Read-Host "Enter a lab-only password" -AsSecureString

New-ADUser -Name "SOC Lab User 01" -SamAccountName "lab.user01" -UserPrincipalName "lab.user01@soclab.local" -Path "OU=SOC-Lab,DC=soclab,DC=local" -AccountPassword $LabPassword -Enabled $true
~~~

Create a second account named lab.user02 using the same method. Keep one account for normal activity and one for controlled tests.

Verify the objects:

~~~powershell
Get-ADUser -Filter * -SearchBase "OU=SOC-Lab,DC=soclab,DC=local"
Get-ADGroup -Identity "SOC-Lab-Helpdesk"
Get-ADGroupMember -Identity "SOC-Lab-Helpdesk"
~~~

Do not add test users to Domain Admins or other built-in privileged groups. Use the custom SOC-Lab-Helpdesk group for membership testing.

## Week 1 — Enable auditing and generate known activity

### Day 1–2: Enable the audit policies

Security events only appear when the relevant audit policy is enabled. In the lab, use Local Security Policy or Group Policy.

On the Domain Controller:
1. Open Group Policy Management.
2. Edit the policy applied to the Domain Controllers OU, or create a dedicated lab GPO.
3. Navigate to Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration.
4. Enable the required Success and Failure settings where applicable.

| Category | Subcategory | Why it matters |
|---|---|---|
| Logon/Logoff | Audit Logon | Successful and failed logons |
| Account Logon | Audit Credential Validation | NTLM credential validation |
| Account Management | Audit User Account Management | User creation and account changes |
| Account Management | Audit Security Group Management | Security group membership changes |
| DS Access | Audit Directory Service Changes | Directory object changes |
| Policy Change | Audit Audit Policy Change | Changes to audit policy |

For a quick lab check, use an elevated Command Prompt:

~~~cmd
auditpol /get /category:*
~~~

After a policy change, refresh policy:

~~~cmd
gpupdate /force
~~~

**Important:** Event ID 5136 depends on Directory Service Changes auditing and suitable auditing configuration on the directory object. Event ID 4662 also requires directory object auditing/SACL configuration. Do not expect these events from every domain change by default.

### Day 3: Generate normal authentication events

1. Sign in to the client with SOCLAB\lab.user01.
2. Lock and unlock the workstation.
3. Sign out and sign in again.
4. Record the approximate times and computer name.
5. Open Event Viewer → Windows Logs → Security on the client and Domain Controller.

Look for Event ID 4624. Review:
- Account name and domain.
- Logon Type.
- Workstation name and source network address, if populated.
- Authentication package.
- Timestamp and computer where the event was recorded.

A logon event on the client and a credential-validation event on the Domain Controller represent different parts of authentication. Do not assume all related records appear on one machine.

### Day 4: Generate controlled failed logons

1. Use only lab.user02.
2. Enter an incorrect password a few times from the lab client.
3. Stop before creating an account lockout unless you specifically want to study lockout behaviour.
4. Record the time and source computer.
5. Search Security logs for Event ID 4625.
6. If the account locks, review Event ID 4740 on the Domain Controller and note the caller computer where available.

Do not run a password-guessing script. The goal is to create a small, known set of failed logons and understand the fields.

### Day 5: Generate a security-group membership change

Run on the Domain Controller:

~~~powershell
Add-ADGroupMember -Identity "SOC-Lab-Helpdesk" -Members "lab.user01"
Get-ADGroupMember -Identity "SOC-Lab-Helpdesk"
~~~

Record the time and administrator account used. Then remove the test user:

~~~powershell
Remove-ADGroupMember -Identity "SOC-Lab-Helpdesk" -Members "lab.user01" -Confirm:$false
~~~

Review Event ID 4728 for a security-enabled global group or 4732 for a security-enabled local group. The event is recorded on the system where the group-management action is audited, commonly the Domain Controller for domain groups.

Check the event's Subject (who made the change), Member (who was added), Group (which group changed) and time.

## Week 2 — Investigate identity alerts

### Day 6–8: Investigation 1 — Repeated failed logons

**Scenario:** An alert reports many failed logons against one account. A successful logon occurs later from the same workstation.

**Step 1 — Establish the time window**

Write down:
- First failed attempt.
- Last failed attempt.
- Successful logon time, if present.
- Account and computer.
- Source IP/workstation.

**Step 2 — Count failures**

Example Splunk search. Field names depend on your Windows data model or add-on:

~~~spl
index=wineventlog EventCode=4625 earliest=-24h
| stats count AS failures dc(TargetUserName) AS distinct_users values(ComputerName) AS computers BY IpAddress
| sort - failures
~~~

If your events use Source_Network_Address, src_ip, Account_Name or another field, map the query to the actual field names first.

Example Sentinel query when Windows Security events are in the SecurityEvent table:

~~~kusto
SecurityEvent
| where TimeGenerated > ago(24h)
| where EventID == 4625
| summarize FailedAttempts=count(), Users=make_set(Account), Computers=make_set(Computer) by IpAddress, bin(TimeGenerated, 15m)
| order by FailedAttempts desc
~~~

Look for:
- One account receiving many attempts.
- One source trying several accounts.
- A success after repeated failures.
- Expected VPN, helpdesk or service-account activity.
- The logon type and source host.

**Step 3 — Check for a successful logon**

Search Event ID 4624 for the same account and source. Confirm that the account, source workstation and time align. A failed-logon spike alone does not prove password spraying or compromise.

**Step 4 — Check activity after the successful logon**

Look for:
- New user or group creation.
- Privileged group membership changes.
- New scheduled tasks or services.
- Unusual remote logons.
- Unexpected PowerShell or command-line activity.

**Step 5 — Decide and document**

Classify the event as:
- Confirmed malicious activity, when evidence supports compromise.
- Benign/authorised, when business context and evidence support normal activity.
- Inconclusive, when available logs are insufficient.

State what evidence is missing. Do not close an alert as false positive only because the user says the activity was legitimate.

### Day 9–10: Investigation 2 — Unexpected group membership change

**Scenario:** Event ID 4728 or 4732 shows that a user was added to a security group.

1. Identify the group and confirm whether it is sensitive.
2. Identify the Subject account that performed the change.
3. Identify the Member account that was added.
4. Compare the timestamp with a change request or approved admin activity.
5. Search for other account-management and logon events by the same Subject.
6. Check whether the new member used the added permissions.
7. If unexpected, document the evidence and escalate through the lab incident procedure.

Do not assume every group addition is malicious. A helpdesk change may be legitimate; an unexplained privilege change outside the normal process needs investigation.

## Week 3 — Centralise logs and build a simple detection

### Day 11–13: Send Windows events to your SIEM

You can complete the project using Event Viewer alone. Central collection is an extension.

Choose one:
- Wazuh agent on the Domain Controller and Windows client.
- Splunk Universal Forwarder.
- Microsoft Sentinel Windows Security Events connector in a supported test environment.

For Wazuh:
1. Add the Windows client and Domain Controller as separate agents.
2. Confirm both agents appear as active.
3. Enable collection of the Security event channel using the supported agent configuration.
4. Restart the agent if configuration changed.
5. Generate one normal logon and one controlled failed logon.
6. Confirm events arrive from the correct host.
7. Check timestamp, event ID, user and source fields before writing a rule.

Do not continue to detection tuning until you can prove that data is arriving.

### Day 14–15: Create a simple detection idea

Start with a threshold and add context only after understanding the baseline.

~~~kusto
SecurityEvent
| where TimeGenerated > ago(7d)
| where EventID == 4625
| summarize Failures=count(), TargetUsers=make_set(TargetAccount), SourceHosts=make_set(WorkstationName) by IpAddress, bin(TimeGenerated, 15m)
| where Failures >= 5
| order by Failures desc
~~~

This is a learning threshold, not a production-ready rule. A real rule needs a baseline, exclusions for known scanners or misconfigured services, correct field mapping and testing against benign activity.

Record:
- Why the rule exists.
- Data source and required fields.
- Query and time window.
- Test event that should trigger it.
- Benign event that should not trigger it.
- Known gaps and tuning ideas.

## Investigation report template

Create reports/identity-investigation-01.md:

~~~markdown
# Identity Investigation Report

## Incident details
- Alert ID:
- Date/time and time zone:
- Domain / host:
- Account:
- Severity:
- Analyst:

## Initial alert
- What triggered the alert?
- Which log source generated it?
- What is known and unknown?

## Evidence collected
| Time | Host | Event ID | Account | Source | Finding |
|---|---|---|---|---|---|

## Analysis
- Failed logon pattern:
- Successful logon:
- Group/account changes:
- Post-authentication activity:
- Business context checked:

## Assessment
- Classification:
- Confidence:
- Scope:
- Evidence gaps:

## Actions and escalation
- Actions taken:
- Action owner:
- Tier 2 escalation reason:
- Next checks:
~~~

## Evidence to capture

- [ ] Lab network diagram with private IPs redacted before publication.
- [ ] AD DS installation and domain join completed.
- [ ] Test OU, users and custom group.
- [ ] Audit policy settings.
- [ ] Event Viewer screenshots for normal and failed logons.
- [ ] Group membership change event.
- [ ] SIEM search with host and account fields visible.
- [ ] Detection query and test results.
- [ ] Two investigation reports.

## Common problems and fixes

| Problem | What to check |
|---|---|
| Client cannot join domain | DNS points to the Domain Controller; time is synchronised; client and server share the lab network |
| No 4625 event | Check that Logon auditing is enabled and that you are viewing the correct computer |
| No 4728 / 4732 event | Check group type, audit policy and whether the action occurred on the expected machine |
| No 5136 event | Verify Directory Service Changes auditing and object-level audit configuration |
| SIEM receives no logs | Check agent status, event-channel configuration, connectivity and query time range |
| Too many events | Narrow the time range and filter by Event ID, host and test account |

## Interview talking points

**How would you investigate a suspicious group membership change?**  
I would identify who made the change, which account was added, which group was affected and whether the change was approved. Then I would check what the account did after receiving the new membership and escalate if the evidence indicates unauthorised privilege change.

**Does Event ID 4625 prove a brute-force attack?**  
No. I would look at the count, target accounts, source, time pattern, logon type and whether a successful logon followed. A single failed login is common.

**Why do you need Domain Controller logs as well as endpoint logs?**  
Authentication and directory changes may be recorded on different systems. Correlating the endpoint, Domain Controller and SIEM timeline gives better context.

## Skills developed checklist

- [ ] Built an isolated AD domain.
- [ ] Joined a Windows endpoint to the domain.
- [ ] Created test users, OU and security group.
- [ ] Enabled and verified audit policies.
- [ ] Explained key authentication and group-change events.
- [ ] Investigated failed logons and group membership changes.
- [ ] Centralised logs into a SIEM.
- [ ] Wrote a tested hunting query.
- [ ] Produced an evidence-based escalation note.

## Next steps

1. Continue to Project 10 for cloud identity and Azure monitoring.
2. Compare on-premises AD events with Entra ID sign-in and audit logs.
3. Use the same identity-investigation workflow for AWS IAM activity in Project 11.
4. Add a detection from the lab only after understanding normal behaviour.

**Estimated effort:** 20–30 hours, depending on VM setup and troubleshooting.  
**Portfolio output:** lab diagram, audit-policy notes, event queries, two investigation reports and one tested detection idea.

**Important:** these are lab activities. Describe them as a home-lab project, not as production Active Directory administration.

## Official reference

- [Microsoft Advanced Audit Policy Configuration](https://learn.microsoft.com/windows-server/identity/ad-ds/plan/security-best-practices/advanced-audit-policy-configuration)
- [Configure Windows event auditing](https://learn.microsoft.com/defender-for-identity/deploy/configure-windows-event-collection)
- [Audit Security Group Management](https://learn.microsoft.com/windows/security/threat-protection/auditing/audit-security-group-management)
