# AI for SOC Analysts — Beginner to Advanced

This guide explains where AI can help in a SOC, how to build a small lab and how to check its output. It builds on the existing Project 8, which already introduces automated threat-intelligence processing and ML-based IOC scoring.

## 1. Start with the difference between automation, ML and AI

- **Automation:** follows fixed rules. Example: when an alert arrives, create a case.
- **Machine learning (ML):** learns patterns from examples. Example: score an IOC using features from a labelled dataset.
- **Large language model (LLM):** works with text and structured prompts. Example: summarise an alert and draft an investigation note.
- **AI agent:** an application that uses a model and tools to complete a task. An agent needs strict permissions and checks.

These terms are related but they are not interchangeable.

## 2. Learn the basics first

Before building an AI SOC tool, understand:
- Python basics, functions, files, JSON and exceptions.
- APIs, HTTP requests, authentication and rate limits.
- SIEM fields, event timestamps and log sources.
- What makes an alert true positive, false positive or inconclusive.
- How to write an investigation timeline and escalation note.

If you cannot investigate the alert manually, you cannot reliably judge whether the AI investigated it correctly.

## 3. Where AI can help in a SOC

| Use case | What AI can do | What the analyst must check |
|---|---|---|
| Alert summary | Explain the alert and related events | Every statement matches the original logs |
| Timeline | Arrange supplied events by time | Time zone, missing events and ordering |
| Query drafting | Suggest SPL or KQL | Syntax, fields and results against test data |
| IOC explanation | Summarise enrichment results | Source, timestamp, confidence and context |
| Case notes | Draft a handover or ticket | Accuracy, sensitive data and missing details |
| ATT&CK mapping | Suggest possible techniques | Evidence supports the technique |

AI output is a draft. It is not evidence by itself.

## 4. Understand the main building blocks

- **Prompt:** instruction and context given to the model.
- **Token/context window:** amount of text the model can process in one request.
- **Structured output:** response in a defined format such as JSON.
- **Embedding:** numerical representation used to compare content.
- **Vector search:** retrieves content that is similar to a query.
- **RAG:** retrieves approved reference material and supplies it to the model.
- **Tool calling:** allows the application to request a defined tool action.
- **Evaluation:** testing the output against known examples and expected results.

## 5. Build a simple AI alert summariser

Use synthetic or redacted lab data only.

Input:
- Alert ID.
- Hostname and test username.
- Alert time and time zone.
- Detection name and severity.
- Selected event records.
- Relevant process, network or authentication fields.

Ask the model to return:
- Short summary.
- Timeline using supplied timestamps.
- Entities observed.
- Evidence references for each important statement.
- Missing information.
- Suggested read-only investigation steps.
- Confidence and uncertainty.

Validate the output:
1. Check that every event reference exists in the input.
2. Check that every hostname, account, IP and time came from the source data.
3. Reject unsupported claims.
4. Confirm the suggested query or investigation step is safe.
5. Have an analyst review the summary before it enters a case.

## 6. Machine learning for threat intelligence

The existing [Project 8](Projects/Project-8-Template.md) introduces an ML-based IOC workflow.

To understand that part, learn:
- What a feature is and how labels are assigned.
- Training, validation and test datasets.
- Class imbalance and data leakage.
- Precision, recall, false positives and false negatives.
- Why accuracy alone can be misleading.
- Model drift and periodic re-evaluation.

Do not treat an ML score as proof that an IP, domain or hash is malicious. Preserve the source intelligence and explain how the score was produced.

## 7. AI security risks

Learn these risks before building an agent:

- **Hallucination:** the model creates an answer that is not supported by evidence.
- **Prompt injection:** untrusted content tries to change the model's instructions.
- **Data leakage:** sensitive logs, credentials or personal data are exposed.
- **Excessive agency:** an agent has more permission than its task requires.
- **Unsafe output handling:** generated queries or commands are executed without checking.
- **Retrieval poisoning:** misleading content enters the knowledge source.
- **Over-trust:** an analyst accepts a confident answer without validating it.

Emails, documents, webpages and log fields are untrusted data. They must not be allowed to override system instructions or grant tools new permissions.

## 8. Human approval and safe automation

Good first use cases:
- Summarise a lab alert.
- Enrich an IOC using an approved source.
- Draft a case note.
- Suggest a query.
- Prepare an escalation summary.

Require explicit human approval for:
- Isolating endpoints.
- Disabling accounts or revoking access at scale.
- Blocking IPs or domains.
- Changing firewall or cloud policies.
- Deleting or quarantining business data.
- Starting recovery actions.

Use read-only permissions by default. Log the input, model/version, retrieved evidence, output, reviewer and final decision. Do not let an AI agent approve its own proposed action.

## 9. Test AI output properly

Create a small test set containing:
1. Benign activity.
2. Suspicious activity with enough evidence.
3. Ambiguous activity.
4. Missing fields.
5. Contradictory timestamps.
6. A prompt-injection string inside an email or log.
7. A source record that the model should not be able to access.

Compare AI output to a manual baseline. Record factual errors, unsupported claims, missed evidence, false positives, false negatives, analyst correction rate, time, latency and cost.

Do not publish accuracy or time-saving figures without a repeatable dataset and test method.

## 10. Follow-on project

Complete [Project 12 — AI-Assisted SOC Triage](Projects/Project-12-AI-Assisted-SOC-Triage.md).

The goal is not to build an autonomous SOC. The goal is to build an assistant that gives an analyst a faster starting point while keeping evidence, privacy and human judgement in control.

## 11. Interview questions

**Can AI replace a SOC analyst?**  
No. AI can assist with repetitive analysis, but analysts must validate evidence, understand business context and make response decisions.

**What is RAG?**  
Retrieval-augmented generation retrieves relevant approved information and supplies it to a language model so the answer can be grounded in that material.

**Why can an AI-generated SIEM query be dangerous?**  
It may use wrong fields, omit filters or return misleading results. Test it against known data before relying on it.

**What is prompt injection?**  
It is untrusted content that attempts to manipulate an AI system's instructions or tool use.

**How do you measure an AI SOC assistant?**  
Check factual accuracy, evidence references, missed findings, false positives, analyst corrections, latency and cost against a manual baseline.

## Official learning references

- [OWASP GenAI Security Project](https://genai.owasp.org/)
- [MITRE ATLAS](https://atlas.mitre.org/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [Microsoft Security documentation](https://learn.microsoft.com/security/)
