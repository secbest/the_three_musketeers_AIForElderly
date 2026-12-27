# Project Context

AI for elderly people living alone.

Link: https://nypxalibaba.nypcloud.com/ps-elderly

## Problem Statement Summary

NYP x Alibaba Cloud Hackathon, technical track (Thu 4 Mar 2027 @ NYP). Teams of 1-4.

**Challenge:** Build a system that reconciles multiple information sources, evaluates urgency and uncertainty, and recommends an appropriate outreach pathway. It must account for service eligibility and capabilities, coordinate needs across multiple organisations, and track requests through acknowledgement and resolution.

**Background:** Seniors living alone go unnoticed because nobody sees the whole picture. Signals are scattered (neighbour no longer sees them at the lift, cut-off utility account, unanswered check-in call, volunteer's worried note).

**Users:** Elderly people living alone first and always. Also neighbours, volunteers, family, community care and active ageing centres, town councils, social service agencies. Many seniors prefer Mandarin, Malay, Tamil or a dialect, and many won't use an app - design for that.

**Required functions:**
1. Reconcile sources: recognise when reports from different channels concern the same person.
2. Weigh urgency and uncertainty: separate "probably nothing" from "knock on the door today"; show confidence and why.
3. Recommend outreach pathway: who responds and how (call, home visit, emergency response).
4. Respect eligibility and capability: only route to organisations that serve the person and can do what is needed.
5. Coordinate across organisations: split multi-part cases and keep everyone in step.
6. Track to resolution: sent, acknowledged, resolved; escalate when stalled.

**Optional ideas (team picks and priority):**
- High priority:
  - Multilingual intake: voice notes or messages in any language, understood and summarised by Qwen.
  - Referral agent: drafts the referral, sends it, and chases organisations that have not acknowledged it.
- Low priority (keep lightweight, build only what the required functions already need):
  - Coordinator view of open cases, their urgency and who is holding them up.
  - Human-checkable explanations: which signals led to the urgency rating.

**Considerations:** Dignity and consent, false alarms vs missed cases, humans in the loop, when the AI is wrong (misreads, merging two people).

**Deliverables:**
- Working prototype (web or mobile), demoed live; the core journey must work end to end.
- Real use of AI (Qwen via Alibaba Cloud Model Studio supported; any suitable model works).
- Live deployed URL (Alibaba Cloud or similar) plus a simple architecture diagram.
- 10-minute presentation: problem, demo, architecture, what's next. Every member ready for Q&A.
- Use mock or synthetic data only. Never put real personal information into the prototype.

**Judging (draft weights, out of 100):** Working prototype 25, AI capability and agentic workflow 20, system and cloud architecture 20, impact and problem fit 20, pitch and demo 15. Bonus +5 for "Built with Qwen" (real part of the user journey). Judges reward appropriate use of AI, not complexity for its own sake.

## Tech Stack

- Coding: Claude
- Deployment: Alibaba
- Code sharing: GitHub
- API: Qwen

## Writing Style

- Use hyphen (-) instead of em dash (—) in all generated documents
