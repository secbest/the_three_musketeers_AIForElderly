# AI for Elderly People Living Alone

NYP x Alibaba Cloud Hackathon - technical track.

## Problem

Seniors living alone often go unnoticed because the warning signs (a neighbour who stops seeing them, a cut-off utility, a missed check-in call, a volunteer's worried note) sit with different people and organisations, so nobody sees the whole picture until it is very late. This project reconciles those scattered signals into one case, weighs urgency and uncertainty, recommends who should respond and how, and tracks each request across organisations until it is resolved. A human stays in the loop, and the system works for seniors who prefer Mandarin, Malay, Tamil or a dialect and who may not use an app.

- Live URL: TBD
- Team: TBD
- How to run: TBD

## Solution

A web app where neighbours, volunteers and family report concerns in any language, by text or voice note, and Qwen turns each report into a summary and structured signals. The system matches reports to the same senior, rates urgency with a confidence level and reasons, and recommends who should respond and how, while a coordinator reviews and approves. A referral agent then drafts and sends referrals to the right organisations, chases any that are not acknowledged, and tracks every request to resolution, so no warning sign is left sitting with one person.

## Task Allocation

| Member | Scope of Features | Features Owned |
|---|---|---|
| Jasper | Owns how reports enter the system and become one reconciled case per senior (intake, Qwen summaries, person matching, audit trail, demo data). | 1. Voice note intake<br>2. Qwen summary and signal extraction<br>3. Automated signal feeds<br>4. Person matching<br>5. Merge and split review<br>6. Case timeline<br>7. Audit log<br>8. Synthetic data seed and reset<br>9. Demo role switcher |
| Zi Xiang | Owns how each case is judged and routed, with a human in control (urgency scoring, eligibility-based pathway recommendation, consent, approval, coordinator board). | 1. Urgency and uncertainty scoring<br>2. Explanation panel<br>3. Human override<br>4. Organisation directory (synthetic)<br>5. Pathway recommendation<br>6. Consent and dignity check<br>7. Approval gate<br>8. Open cases board |
| Darrius | Owns how a recommendation becomes action and reaches resolution (referral agent, case split, chasing, organisation responses) plus the text report form and deployment. | 1. Referral drafting<br>2. Referral sending (simulated)<br>3. Multi-part case split<br>4. Chase and escalation<br>5. Organisation response screen<br>6. Simulated responder<br>7. Multilingual text report<br>8. Blocker view<br>9. Deployment and architecture diagram |

Individual design documents: [Jasper](docs/design/jasper.md), [Zi Xiang](docs/design/zi-xiang.md), [Darrius](docs/design/darrius.md).
