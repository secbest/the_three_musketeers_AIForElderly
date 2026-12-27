# Design Document - Darrius

**Scope:** Referral Agent and Tracking

## Features owned

| Feature | User roles | Complexity |
|---|---|---|
| Referral drafting | System | Medium |
| Referral sending (simulated) | System | Low |
| Multi-part case split | System, Coordinator | High |
| Chase and escalation | System | High |
| Organisation response screen | Org staff | Medium |
| Simulated responder | System | Low |
| Multilingual text report | Reporter | Low |
| Blocker view | Coordinator | Medium |
| Deployment and architecture diagram | Team | Medium |

## Purpose

A recommendation only helps if someone acts on it. This track turns an approved recommendation into referrals to the right organisations, splits multi-part cases into linked tasks, chases anything not acknowledged, and follows every task from sent to resolved. It also provides the organisation-side screen, the form for text reports, the blocker view, and the live deployment, so the whole journey runs end to end for judges.

## User flows

1. **Text report (Reporter):** Submit a concern in any language through a simple form. It becomes a Report in Jasper's pipeline.
2. **Split (System, Coordinator):** An approved case with several needs, for example a home visit, restored utilities and a deep clean, becomes linked Tasks, each with an owner organisation, a due time and any dependency.
3. **Draft and send (System):** For each Task, the agent drafts a referral in the receiving organisation's language, using only the information that organisation needs. It sends it to the mock organisation inbox only if the case's approval flag is set.
4. **Respond (Org staff):** The organisation's screen shows its inbox. Staff acknowledge, update and resolve each referral, or decline it with a reason.
5. **Simulated responder (System):** Mock organisations respond on a schedule: fast, slow or silent. This makes the chase happen live in the demo.
6. **Chase and escalate (System):** A timer checks every Task against its deadline.
   - First overdue: send a reminder.
   - Still overdue: chase again and tell the Coordinator.
   - Still overdue: escalate, or propose an alternate organisation for the Coordinator to approve.
   Every step is logged.
7. **Blocker view (Coordinator):** For each open case, show which task and which organisation is holding it up and for how long.
8. **Deploy:** Host the app on Alibaba Cloud and keep a simple architecture diagram.

## Data model (inputs and outputs)

Field names are proposed and must be agreed with Jasper and Zi Xiang.

| Entity | Key fields | Darrius |
|---|---|---|
| Task (referral) | id, case_id, org_id, action_type, language, draft, status, depends_on, due_by, sent_at, ack_at, resolved_at, chase_count | Owns |
| ChaseEvent | id, task_id, step, channel, message, timestamp | Owns |
| Organisation (response_profile) | fast, slow or silent behaviour for the simulated responder | Reads, sets profile |
| AuditEvent | actor, action, before, after | Writes every send, chase and escalation |

**Task status (proposed):** draft, pending_approval, sent, acknowledged, in_progress, resolved. Side states: stalled, escalated, declined, reassigned.

**Input from Zi Xiang:** an approved Case, a recommended pathway and eligible organisations. **Output:** Task statuses back onto the Case, visible on the open cases board.

## AI usage (Qwen)

- **Drafting:** referral and chase messages in the recipient's language, with a plain-English copy for the Coordinator.
- **Agent loop:** Qwen chooses the next step through function calling, using a small set of tools: send_referral, check_status, send_chase, escalate and propose_reassign.
- **Guardrails:** timers and approval checks are deterministic code, not left to the model. The agent cannot send without the approval flag, and every action is logged.
- **Data minimisation:** the draft includes only what the receiving organisation needs, not the full case.

## Interfaces with other members

- **From Zi Xiang:** approved recommendation and eligible organisations. The agent respects the approval gate.
- **To Jasper:** text reports enter his pipeline. Task events go into the shared AuditEvent log.
- **Shared with Jasper:** the Qwen prompt and language-handling module.
- **To Zi Xiang:** task status for the open cases board.

## Risks and open questions

- **Live chase timing:** real deadlines are hours or days. Use compressed timers (seconds or minutes) set by configuration, and test the demo script end to end.
- **Agent acting too freely:** a send without approval is a serious failure, so enforce it in code.
- **Dependency tracking:** a deep clean may need utilities restored first. Keep dependencies simple (one level).
- **Deployment risk:** it carries 25 points for running live. Deploy early and often, not on the last day.
- **Open questions:** Which Alibaba Cloud services (for example a single server or serverless)? What compressed timings suit the demo? How many mock organisations are needed?

## Out of scope

- Real sending of messages, email, SMS or calls. Referrals go to mock inboxes.
- Real agency systems or utility providers.
- Native mobile app.
- Production hardening such as high availability and compliance.
