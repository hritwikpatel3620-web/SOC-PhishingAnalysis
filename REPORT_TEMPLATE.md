# Incident Report Template (for Phase 9)

This is the template that will be filled in once the full attack and investigation (Phases 5-8) are complete. It combines the Pre-IR / formal-IR framework this lab follows with standard incident-report practice, informed by NIST SP 800-61 Rev. 3.

Notes specific to this lab (see the project plan in the main README for the full 9-component artifact checklist and the 10-step framework this maps to):
- Section 5's evidence table below is a summary view only — the real investigation uses all 9 phishing-artifact components (header, authentication protocols, URL/domain, attachment, body/content, MIME/encoding, infrastructure/network, behavioral/campaign, triage/response), each backed by a real IOC pulled from the lab.
- Section 6's MITRE mapping will have 4 rows for this lab's chain: Initial Access (T1566.002), Credential Access, Valid Accounts (T1078), and Exfiltration (T1041) — only techniques actually demonstrated get listed.
- Section 7 is where the False-Positive-vs-True-Positive branch gets decided and documented; a benign/FP result can be closed here without proceeding to section 8.

---

## 1. Incident overview

| Field | Details |
|---|---|
| Incident ID | IR-001 |
| Incident title | |
| Detection source | |
| Detection date and time | |
| Assigned analyst | |
| Severity | Critical / High / Medium / Low |
| Classification | True Positive / False Positive / Benign True Positive |
| Status | Open / Contained / Resolved / Closed |

## 2. Executive summary

- What happened?
- Which assets and users were affected?
- What was the business impact?
- What actions were taken?
- What is the current incident status?

## 3. Incident scenario

- Initial detection and suspected attack vector
- Observed adversary behavior
- Incident timeline
- Affected environment

## 4. Pre-IR — Investigation

| Stage | What to document |
|---|---|
| Validate | Alert details, supporting evidence and classification |
| Correlate | Related events, telemetry, artifacts and IOCs |
| Scope | Affected endpoints, accounts, systems and data |
| Prioritize | Severity, confidence, urgency and business impact |

## 5. Evidence and artifacts

| Evidence type | Examples |
|---|---|
| Email | Headers, URLs, attachments |
| Endpoint | Process trees, file hashes, registry changes |
| Network | IP addresses, DNS queries, connections |
| Identity | Authentication logs, account changes |
| SIEM | Alert IDs, queries, correlated events |
| Threat intelligence | IOC reputation and contextual findings |

## 6. MITRE ATT&CK mapping

| Tactic | Technique | Technique ID | Supporting evidence |
|---|---|---|---|
| | | | |

Only map techniques supported by actual investigation evidence.

## 7. Investigation decision

Document the FP/TP decision here. A benign true positive (or false positive) can be documented and closed without proceeding to full incident response.

## 8. Incident response

(Only completed if section 7 confirms a true positive.)

| Phase | What to document |
|---|---|
| Containment | Actions taken to limit damage |
| Eradication | Removal of malicious artifacts and underlying causes |
| Recovery | Restoration of systems and verification |
| Post-incident review | Lessons learned and security improvements |

## 9. Root cause and impact assessment

- Root cause
- Exploited vulnerability or security weakness
- Business impact
- Data exposure
- Affected assets
- Remaining risk

## 10. Recommendations

- Preventive security improvements
- Detection rule improvements
- Logging and monitoring gaps
- Vulnerability remediation
- Assigned owners and remediation deadlines

## 11. Appendices

- Incident timeline
- IOC inventory
- SIEM/Wazuh queries
- Raw logs
- Screenshots
- Evidence hashes and chain-of-custody records, where applicable
