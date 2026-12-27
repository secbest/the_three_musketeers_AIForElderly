# Understanding of the Brief

Source: CLAUDE.md (problem statement summary). Items marked (inferred) are not stated in the brief and need team confirmation.

## 1. Core problem

Warning signs about a senior living alone are scattered across neighbours, volunteers, family, utilities and check-in calls. Nobody sees the whole picture, so nobody acts until it is very late. The system must join these signals into one view, judge how urgent and how certain the situation is, send the right organisation to act, and follow through until resolved.

## 2. User roles and what each needs to do

| Role | Needs to do |
|---|---|
| Elderly person living alone (first and always) | Be reached in their own language (Mandarin, Malay, Tamil, dialect, English), possibly without an app. Keep dignity and give consent. |
| Neighbour, volunteer, family (high priority) | Report a concern easily (message, voice note, visit notes) in any language. |
| Coordinator (inferred: the person using the "coordinator view of open cases") | Review merged cases, see urgency, confidence and reasons, approve or override the recommendation, watch open and stalled cases. |
| Responding organisations (community care and active ageing centres, town councils, social service agencies) | Receive referrals suited to their eligibility and capability, acknowledge them, update status, mark resolved. |
| Judges (hackathon only) | See the core journey run live and end to end. |

## 3. Most important workflows end to end

1. **Intake:** a report arrives (neighbour message, volunteer note, missed check-in, family call), possibly as a voice note in any language, and is summarised.
2. **Reconcile:** match the report to an existing person or create a case. Handle two reports about one person, and avoid merging two different people.
3. **Assess:** score urgency and uncertainty, from "probably nothing" to "knock on the door today", with confidence and reasons a human can check.
4. **Recommend pathway:** choose who responds and how (call, home visit, emergency response), filtered by eligibility and capability.
5. **Coordinate:** split a multi-part case (for example home visit, utilities restored, deep clean) across organisations and keep them in step.
6. **Track to resolution:** sent, acknowledged, resolved. Escalate when a request stalls.
7. **Human in the loop:** a person reviews and can correct the AI at the key decisions (inferred: at least the pathway recommendation and any merge).

The demo must show this loop working live, with synthetic data.

## 3b. Chosen ideas to go deep on, and priority

The brief offers four optional ideas and suggests picking one or two. The team picks:

**High priority**
1. **Multilingual intake:** voice notes or messages in any language, understood and summarised by Qwen. It feeds structured signals into reconcile and assess (steps 1-3).
2. **Referral agent:** drafts the referral, sends it, and chases organisations that have not acknowledged it. It covers steps 4-6, shows tool use and action for the AI capability score, and uses the multilingual work to write referrals and chases in the recipient's language. Use simulated organisations that acknowledge or ignore on a schedule so the chase can happen live in the demo.

**Low priority** (keep lightweight, do not go deep)
3. **Coordinator view:** the screen the demo runs on. It shows open cases, their urgency and who is holding them up, including the agent's chasing.
4. **Human-checkable explanations:** a simple panel listing which signals led to the urgency rating. A basic version is needed anyway for required function 2.

Fallback if time is short: swap the referral agent for explainable urgency, which is cheaper but gives a less memorable demo.

## 4. Highest-risk or most complex areas

- **Entity resolution (reconcile sources):** recognising the same person across messy reports, and the harm of wrongly merging two people or splitting one.
- **Urgency and uncertainty scoring:** balancing false alarms against missed cases, and explaining the score in a way a human can verify.
- **Eligibility and capability routing:** needs a believable model of organisations (who serves whom, what they can do), built from synthetic data.
- **Multi-organisation coordination:** splitting one case into linked tasks and keeping status consistent.
- **Tracking and escalation:** state changes over time, timeouts and stalled-request logic that must actually work in the live demo.
- **Multilingual and voice intake:** accuracy of Qwen summaries across languages and dialects.
- **Dignity, consent and AI errors:** designing safe behaviour for when the AI is wrong.
- **Delivery risk:** a live end-to-end demo on a deployed URL, with an architecture diagram and a 10-minute pitch. Judges give 25 points for it running live end to end.

## 5. Out of scope for the PoC

The brief does not contain an explicit out-of-scope list. What it states:

- Real personal information. Only mock or synthetic data is allowed.
- Complexity for its own sake. Judges reward appropriate use of AI.
- Qwen is not mandatory (any suitable model works), though the +5 bonus rewards it.

Inferred (confirm with the team):

- Integration with real agencies, utility providers or emergency services. Use simulated organisations and mock send, acknowledge and resolve.
- Real production data, authentication and compliance. Use synthetic data and basic safeguards only.
- A native app for seniors. A web prototype meets the brief.
- Full coverage of every language and dialect. Show a few representative languages.
- Real emergency dispatch. The system recommends a pathway and a human acts.
- A heavy database service. Simple storage is enough.
