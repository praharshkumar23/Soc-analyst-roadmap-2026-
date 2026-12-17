# SOAR Learning Guide for SOC Analysts

This guide builds on the existing Project 7. It explains SOAR in simple terms and shows how to move from a manual SOC process to a controlled playbook.

## 1. What is SOAR?

SOAR means Security Orchestration, Automation and Response.

- **Security orchestration:** connects security tools so they can share information.
- **Automation:** performs repeatable tasks such as parsing an alert or checking an IOC.
- **Response:** helps the analyst take the next action, such as creating a case or requesting endpoint isolation.

A SOAR platform does not replace the SIEM or EDR.

| Tool type | Main job |
|---|---|
| SIEM | Collects and correlates logs and raises alerts |
| EDR | Provides endpoint telemetry and endpoint response controls |
| Threat intelligence | Adds context to IPs, domains, URLs and hashes |
| Case management | Stores incident details, evidence and investigation notes |
| SOAR | Connects tools and runs playbooks |
| Analyst | Validates evidence and owns the incident decision |

## 2. Where SOAR fits in a SOC

Example: a phishing alert reaches the SIEM.

1. SIEM sends the alert to the SOAR platform.
2. SOAR checks that required fields are present.
3. SOAR extracts the sender, URL, domain, attachment hash and recipient.
4. SOAR enriches the indicators using approved sources.
5. SOAR creates or updates an incident case.
6. SOAR sends the evidence and a recommended next step to the analyst.
7. The analyst reviews the evidence and decides whether to escalate or request containment.
8. The workflow records the decision and result.

Start with steps 1–6. Add response actions only after enrichment and case creation work reliably.

## 3. Main SOAR concepts

- **Playbook:** documented workflow for a type of alert.
- **Trigger:** event that starts the workflow, such as a webhook or SIEM alert.
- **Action:** step performed by the workflow, such as an API request.
- **Connector/integration:** connection to another product or service.
- **Webhook:** HTTP endpoint that receives an event from another system.
- **Enrichment:** adding context to an alert, such as IP reputation or domain information.
- **Case management:** storing findings, evidence, status and ownership.
- **Human approval:** analyst confirmation before a disruptive response.
- **Audit trail:** record of what ran, what it changed and who approved it.

## 4. Tools used in this repository

The existing Project 7 uses:
- **Wazuh:** collects endpoint/security events and generates alerts.
- **Shuffle:** orchestrates workflows and integrations.
- **TheHive:** manages cases and observables.
- **VirusTotal or another approved source:** provides indicator context.

Product interfaces, APIs, editions and free tiers change. Follow the current official documentation and check API limits before building the integration.

## 5. Build the workflow in stages

### Stage A — Manual playbook

Before automating, write the response steps on paper.

For a phishing alert, define:
- What information is required?
- How will the analyst validate the alert?
- Which indicators should be extracted?
- Which sources may be used for enrichment?
- What evidence should go into the case?
- Who approves containment?
- What should happen if an API or integration fails?

### Stage B — Enrichment only

Build a workflow that:
1. Receives a test alert.
2. Validates the input fields.
3. Extracts an IP, domain, URL or hash.
4. Queries an approved enrichment source.
5. Adds the returned context to a case or report.
6. Logs the result.

Do not block indicators or isolate endpoints at this stage.

### Stage C — Analyst approval

Add an approval step after enrichment.

The approval screen or case should show:
- Original alert.
- Enrichment results and source timestamps.
- Affected user and host.
- Reason for the proposed action.
- Expected impact.
- Approver identity and time.
- Success or failure result.

The workflow must stop when approval is missing, expired or rejected.

### Stage D — Controlled response

Only in a lab, add one harmless or reversible test action after approval. Record the action and test its rollback path.

In a real environment, endpoint isolation, account disablement, firewall changes and blocking require the organisation's response authority and change controls.

## 6. Essential engineering checks

- Keep API keys in encrypted credential storage or a secret manager.
- Use least-privilege service accounts.
- Validate webhook payloads before using their content.
- Handle duplicate alerts safely so the same event does not create repeated actions.
- Handle rate limits, timeouts and unavailable APIs.
- Log every workflow step and error.
- Add a manual fallback.
- Do not put credentials, real customer data or sensitive logs in screenshots or GitHub.

## 7. Test cases

Test the playbook with:
1. A normal alert with all required fields.
2. An alert missing a required field.
3. A duplicate alert.
4. An enrichment API timeout.
5. An API rate-limit response.
6. A rejected approval.
7. An expired approval.
8. A failed case-creation step.

For each test, record the expected result and what actually happened.

## 8. What to document

- Workflow diagram.
- Trigger and input schema.
- Integrations and permissions.
- Example redacted payload.
- Enrichment sources and timestamps.
- Approval path.
- Error handling and retry behaviour.
- Audit trail.
- Limitations and rollback method.

## 9. Interview questions

**What is the difference between SIEM and SOAR?**  
SIEM collects and correlates events to detect activity. SOAR connects tools and automates repeatable steps after an event or alert.

**Does SOAR always block an IP automatically?**  
No. The workflow should consider confidence, scope, business impact and the organisation's approval process.

**What happens if an API is unavailable?**  
The playbook should log the failure, avoid pretending enrichment succeeded and send the case for manual review.

**Why is human approval important?**  
A false positive or incorrect target can interrupt business operations. The analyst must validate disruptive actions.

## 10. Continue learning

- Existing [Project 7 — Automated Phishing Responder](Projects/Project-7-Template.md).
- Existing [Project 8 — Threat Intelligence Platform](Projects/Project-8-Template.md).
- [SIEM Tools Lab Guide](SIEM-TOOLS-LAB-GUIDE.md).
- [AI for SOC Learning Guide](AI-FOR-SOC-LEARNING-GUIDE.md).

**Remember:** automate the repeatable checks first. Keep the incident decision with the analyst.
