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
