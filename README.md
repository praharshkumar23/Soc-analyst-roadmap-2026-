# SOC Analyst Learning Roadmap

A structured, self-paced learning path for building practical Security Operations Center (SOC) skills — from networking and operating-system fundamentals to alert triage, SIEM investigations, threat hunting, detection engineering, cloud monitoring and AI-assisted analysis.

This repository contains learning guides and **12 project guides/templates**. Some projects are detailed walkthroughs; others are structured exercises that require you to build and validate the lab yourself. Treat the material as a learning reference, not as proof of production deployment or a job guarantee.

---

## Start here

Follow this order instead of jumping between tools and projects.

| Step | Resource | Purpose |
|---|---|---|
| 1 | [Quick Start Guide](QUICK-START-GUIDE.md) | A short entry point and first-week plan |
| 2 | [Beginner Basics](BEGINNER-BASICS.md) | Networking, Linux, Windows and security fundamentals |
| 3 | [SOC Complete Guide](SOC-COMPLETE-GUIDE.md) | SOC workflow, alert handling and investigation basics |
| 4 | [SIEM Tools Lab Guide](SIEM-TOOLS-LAB-GUIDE.md) | Practice with Splunk, Sentinel, Wazuh and related tools |
| 5 | [Project Portfolio](PROJECT-PORTFOLIO.md) | Choose a project and document the work |

## Learning path

| Stage | Focus | Main material |
|---|---|---|
| 1. Foundations | TCP/IP, DNS, common ports, Linux, Windows and security concepts | [Beginner Basics](BEGINNER-BASICS.md) |
| 2. SOC operations | Alert triage, investigation, escalation and incident handling | [SOC Complete Guide](SOC-COMPLETE-GUIDE.md) |
| 3. SIEM practice | Log sources, searches, filtering and investigation workflows | [SIEM Tools Lab Guide](SIEM-TOOLS-LAB-GUIDE.md) |
| 4. Core projects | Monitoring, phishing, incident response, forensics, hunting and detection | [Projects 1–6](#project-library) |
| 5. Automation | SOAR workflows and threat-intelligence processing | [SOAR Learning Guide](SOAR-LEARNING-GUIDE.md) |
| 6. Specialisation | Identity, Azure, AWS and AI-assisted SOC triage | [Projects 9–12](#project-library) |

## Project library

Work through the core SOC projects before moving into automation or cloud-focused exercises.

### Core SOC skills

| # | Project | Main practice |
|---|---|---|
| 1 | [Live SOC Alert Monitoring](Projects/Project-1-Template.md) | Alert review, triage and analyst notes |
| 2 | [Phishing Email Analysis](Projects/Project-2-Template.md) | Email headers, URL analysis and IOC extraction |
| 3 | [SOC Incident Response](Projects/Project-3-Template.md) | SIEM searches, event correlation and investigation |
| 4 | [Ransomware Investigation](Projects/Project-4-Template.md) | Windows artefacts, memory and network evidence |
| 5 | [Threat Hunting with SIEM](Projects/Project-5-Template.md) | Hypothesis-led searches and activity validation |
| 6 | [Detection Engineering](Projects/Project-6-Template.md) | Detection logic, testing and rule documentation |

### Automation and threat intelligence

| # | Project | Main practice |
|---|---|---|
| 7 | [Automated Phishing Responder](Projects/Project-7-Template.md) | SOAR workflow design and controlled response |
| 8 | [Threat Intelligence Platform](Projects/Project-8-Template.md) | IOC enrichment, prioritisation and automation |

### Identity, cloud and AI

| # | Project | Main practice |
|---|---|---|
| 9 | [Active Directory and Identity Monitoring](Projects/Project-9-Active-Directory-and-Identity-Monitoring.md) | Authentication and privileged-group activity |
| 10 | [Azure and Microsoft Sentinel Monitoring](Projects/Project-10-Azure-and-Sentinel-Cloud-Monitoring.md) | Entra ID, Azure Activity Log and KQL |
| 11 | [AWS CloudTrail and GuardDuty Investigation](Projects/Project-11-AWS-CloudTrail-and-GuardDuty-Investigation.md) | IAM activity, audit events and GuardDuty findings |
| 12 | [AI-Assisted SOC Triage](Projects/Project-12-AI-Assisted-SOC-Triage.md) | Evidence-grounded summaries and analyst validation |

## Supporting guides

| Guide | What it covers |
|---|---|
| [SOC Interview Preparation](SOC-INTERVIEW-PREPARATION-GUIDE.md) | Foundational questions and scenario-based practice |
| [SOAR Learning Guide](SOAR-LEARNING-GUIDE.md) | Playbooks, integrations, approvals and safe automation |
| [Cloud SOC Learning Guide](CLOUD-SOC-LEARNING-GUIDE.md) | Azure and AWS logging for SOC investigations |
| [AI for SOC Learning Guide](AI-FOR-SOC-LEARNING-GUIDE.md) | AI use cases, limitations and security risks |
| [Integration Guide](INTEGRATION-GUIDE.md) | How SOC, SIEM, SOAR, cloud and AI fit together |

## How to use each project

Do the work in your own lab or an authorised training environment. Keep a record of:

- **Objective and scope:** what you are investigating and what is outside scope.
- **Environment:** tools, versions, data sources and relevant configuration.
- **Investigation:** commands or queries used, evidence collected and decisions made.
- **Findings:** what the evidence supports, what remains uncertain and whether the alert is benign or suspicious.
- **Mistakes and corrections:** what did not work, why it failed and how you fixed it.
- **Outcome and limitations:** result, unresolved questions and the next action you would recommend.

Do not copy example metrics or resume statements as personal results. Only report activity you actually completed and can explain.

## Safety notes

- Use isolated lab systems and datasets you are authorised to access.
- Do not test against real organisations, public systems or accounts without explicit permission.
- Never commit passwords, API keys, tokens, personal data or unredacted organisational logs.
- Check cloud pricing before enabling services, and remove test resources when finished.
- Treat automated response actions as high impact. Test enrichment and case creation first; require analyst approval before blocking, isolating or disabling accounts.

## Repository layout

```text
.
├── README.md
├── Projects/          # 12 practical project guides and templates
└── *.md               # Learning, SIEM, interview, cloud, SOAR and AI guides
```

## Maintainer

Maintained by [Praharsh Kumar](https://github.com/praharshkumar23) as a personal SOC learning resource. The guides are revised as the material develops. Check each project's prerequisites and current tool documentation before following technical steps.
