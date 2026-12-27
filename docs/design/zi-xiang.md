# Design Document - Zi Xiang

**Scope:** Assessment, Routing and Oversight

## Features owned

| Feature | User roles | Complexity |
|---|---|---|
| Urgency and uncertainty scoring | System | High |
| Explanation panel | Coordinator | Low |
| Human override | Coordinator | Low |
| Organisation directory (synthetic) | Coordinator, Org staff | Medium |
| Pathway recommendation | System, Coordinator | High |
| Consent and dignity check | Coordinator (the senior is the data subject, not a user of the screen) | Medium |
| Approval gate | Coordinator | Medium |
| Open cases board | Coordinator | Medium |

## Purpose

A reconciled case still needs a decision: how urgent is it, how sure are we, and who should act. This track scores urgency and uncertainty with reasons a person can check, recommends an outreach pathway, and only suggests organisations that serve the senior and can do what is needed. It keeps a human in control through override, consent checks and an approval gate, and gives the Coordinator one board of every open case.

## User flows

1. **Score (System):** When a Case gets a new Signal, recompute urgency (proposed levels: monitor, check-in call, visit today, emergency), a confidence value, and the list of signals behind it.
2. **Review (Coordinator):** Opens a case and sees the rating, confidence and the explanation panel showing which signals drove it. The Coordinator can override the rating or recommendation and must give a reason.
3. **Recommend pathway (System, Coordinator):**
   - Filter the organisation directory by area, who they serve, languages, hours and capability.
   - Rank the remaining organisations and propose a pathway (call, home visit or emergency response).
   - Show why excluded organisations were excluded.
4. **Consent and dignity check (Coordinator):** Show the senior's consent status before any outreach.
   - On record: proceed.
   - Unknown: flag, and suggest the least intrusive first step, such as a friendly call.
   - Declined: block sending unless the Coordinator overrides with a reason.
5. **Approval gate (Coordinator):** High-impact recommendations wait for approval before Darrius's agent sends anything. Proposed triggers: home visit or emergency pathway, low confidence, or consent not on record.
6. **Open cases board (Coordinator):** List every open case by urgency and status, with filters.

## Data model (inputs and outputs)

Field names are proposed and must be agreed with Jasper and Darrius.

| Entity | Key fields | Zi Xiang |
|---|---|---|
| Case (extra fields) | urgency, urgency_confidence, reasons[], recommended_pathway, approval_status, override_reason | Writes |
| Organisation | id, name, type, areas[], serves[], languages[], capabilities[], hours, response_profile | Owns (synthetic) |
| Person | consent_status, consent_note, consent_date | Writes consent fields |
| AuditEvent | actor, action, before, after | Writes every score, override and approval |

**Input from Jasper:** Case with Signals and match confidence. **Output to Darrius:** an approved Case with a recommended pathway and a ranked list of eligible organisations.

## AI usage (Qwen)

- **Urgency reading:** rules weight each signal type, recency and how many independent sources agree. Qwen reads the free text for nuance the rules miss, such as "has not collected mail for a week", and returns structured JSON.
- **Explanations:** Qwen writes the plain-language "why this rating" text, based only on the listed signals.
- **Routing stays rule-based:** eligibility and capability filtering is deterministic so it can be checked and explained. Qwen only writes the rationale.

## Interfaces with other members

- **From Jasper:** reconciled Cases with Signals and match confidence.
- **To Darrius:** approved recommendation and eligible organisations. Darrius's agent must not send without an approval flag.
- **Shared with Darrius:** the Organisation directory (Darrius's simulated responders and response screen read it).
- **All:** Case schema and the AuditEvent log.

## Risks and open questions

- **False alarms against missed cases:** Too many alarms wear out coordinators, and a missed case is serious. Proposal: when uncertain but potentially severe, recommend the lowest-intrusion step that resolves the doubt (a call), flag it clearly, and never reach "emergency" from a single weak signal. Tune thresholds on a set of synthetic test cases.
- **Over-trusting the AI:** Show confidence and reasons beside every rating, and make override one click.
- **Believable eligibility rules:** Real agencies have real criteria, but we only have synthetic ones. Keep the directory small and realistic in type.
- **Open questions:** How many urgency levels? What confidence threshold forces approval? What is the default when consent is unknown? Who counts as the Coordinator in the demo story?

## Out of scope

- Training a machine-learning model. Rules plus Qwen are enough.
- Real agency eligibility criteria or real emergency dispatch. The system recommends and a human acts.
- A consent capture flow for the senior. A volunteer or Coordinator records consent on their behalf.
- Analytics and reporting beyond the open cases board.
