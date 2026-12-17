# Project 12: AI-Assisted SOC Triage

**Level:** Advanced  
**Focus:** Evidence-grounded alert summaries, query assistance and analyst validation.

## Objective
Build a small assistant that summarises a synthetic SOC alert and related lab events. It may recommend read-only investigation steps, but it must not take containment actions.

## Requirements
- Basic SOC alert-triage understanding.
- Python and JSON basics.
- A small synthetic dataset.
- An LLM or local model approved for the exercise.
- No production logs, personal data or secrets.

## Tasks
1. Create synthetic alerts for benign, suspicious and ambiguous activity.
2. Define input fields such as alert ID, hostname, test user, timestamp, event source and event details.
3. Ask the model for a short summary and timeline.
4. Require evidence references for each material claim.
5. Ask the model to list missing information and suggested read-only checks.
6. Reject output that references events or fields not present in the input.
7. Compare the output with a manual analyst investigation.
8. Record incorrect claims, missed evidence, latency and cost.
9. Test the assistant with an instruction embedded inside a synthetic email or log field.
10. Confirm that the assistant cannot isolate devices, disable accounts or block network traffic.

## Required guardrails
- Use synthetic or properly redacted lab data.
- Keep API keys in environment variables or a secret manager.
- Treat email bodies, documents and log fields as untrusted input.
- Use read-only permissions by default.
- Require human approval for any future response integration.
- Log the model/version, input record IDs, output and reviewer decision.

## Evaluation
Measure factual accuracy, evidence traceability, unsupported claims, missed events, false positives, false negatives, analyst correction rate, latency and cost. Do not claim an accuracy percentage without a repeatable test set and documented method.

## Deliverables
- Simple architecture diagram.
- Synthetic input examples.
- Output schema.
- Prompts and validation logic.
- Manual vs AI comparison table.
- Failure cases and safety controls.
- Analyst-reviewed sample case note.

## Interview questions

**Can AI replace an SOC analyst?**  
No. It can help summarise and organise evidence, but the analyst validates the findings and owns the response.

**What is prompt injection?**  
Untrusted content attempts to manipulate the model's instructions or tool use.

**Why must AI-generated KQL or SPL be tested?**  
The query may use incorrect fields, omit filters or return misleading results. Validate it against known data.

**What is RAG?**  
Retrieval-augmented generation retrieves approved reference material and provides it to the model to help ground its answer.

## Safety
Do not connect this learning project to production response tools. AI output is a draft, not an authoritative finding.
