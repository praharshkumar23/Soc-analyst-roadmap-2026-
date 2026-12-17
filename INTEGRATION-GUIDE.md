# Integration Guide — SOC, SIEM, SOAR, Cloud and AI

This page explains how the existing tools and the new learning tracks fit together.

## Simple SOC flow
1. **Data sources:** Windows, Linux, identity, endpoint, network and cloud services create logs.
2. **Collection:** agents, forwarders and connectors send selected data to the SIEM.
3. **SIEM:** searches and detection rules identify activity that needs investigation.
4. **EDR and other tools:** provide endpoint, email, network or identity context.
5. **Threat intelligence:** adds reputation and relationship data to indicators.
6. **SOAR:** connects systems, enriches alerts and prepares cases.
7. **AI assistance:** can summarise supplied evidence or draft queries and notes.
8. **Analyst:** validates evidence, makes the incident decision and approves response actions.

## Related guides
- [Beginner Basics](BEGINNER-BASICS.md)
- [SOC Complete Guide](SOC-COMPLETE-GUIDE.md)
- [SIEM Tools Lab Guide](SIEM-TOOLS-LAB-GUIDE.md)
- [SOAR Learning Guide](SOAR-LEARNING-GUIDE.md)
- [Cloud SOC Learning Guide](CLOUD-SOC-LEARNING-GUIDE.md)
- [AI for SOC Learning Guide](AI-FOR-SOC-LEARNING-GUIDE.md)
- [Project Portfolio](PROJECT-PORTFOLIO.md)

## Example: phishing alert
A SIEM creates an alert. SOAR extracts the sender and URL, checks approved enrichment services and creates a case. AI may draft a short summary using the supplied evidence. The analyst checks the email, recipient, endpoint activity and enrichment result before deciding whether to escalate or request containment.

The workflow should record the evidence, sources, timestamps, analyst decision and any action taken.
