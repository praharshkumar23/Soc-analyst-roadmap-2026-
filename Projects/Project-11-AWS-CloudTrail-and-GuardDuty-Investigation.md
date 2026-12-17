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
