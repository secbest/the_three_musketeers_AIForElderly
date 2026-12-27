# Design Document - Jasper

**Scope:** Intake and Case Reconciliation

## Features owned

| Feature | User roles | Complexity |
|---|---|---|
| Voice note intake | Reporter | High |
| Qwen summary and signal extraction | System, Coordinator | Medium |
| Automated signal feeds | System | Low |
| Person matching | System | High |
| Merge and split review | Coordinator | Medium |
| Case timeline | Coordinator | Low |
| Audit log | Coordinator | Low |
| Synthetic data seed and reset | All | Low |
| Demo role switcher | All | Low |

## Purpose

Warning signs about a senior arrive from different people and systems, in different languages, with no common identifier. This track turns every incoming report into structured signals and attaches it to exactly one senior's case, so the rest of the system sees the whole picture. It also provides the synthetic demo data, the role switcher and the audit trail that make the live demo repeatable and explainable.

## User flows

1. **Voice report (Reporter):** A neighbour, volunteer or family member records or uploads a voice note. The system transcribes it, detects the language, and shows the Qwen summary and extracted signals back to the reporter to confirm or fix. It is then saved as a Report.
2. **Automated signal (System):** A seeded feed event, such as a missed check-in or a utility cut-off, enters the same pipeline as a Report with channel "system".
3. **Match:** For each new Report the system ranks candidate seniors.
   - High confidence: link to that person's case automatically.
   - Medium confidence: send to the Coordinator review queue.
   - Low confidence: open a new case.
4. **Merge and split review (Coordinator):** Shows two cases or reports side by side with the matching evidence. The Coordinator confirms, rejects, merges or splits, and must give a reason.
5. **Case timeline (Coordinator):** One time-ordered view of every report, signal, AI suggestion and human decision for a senior.
6. **Demo setup (All):** Reset and reload the synthetic data, then switch between Reporter, Coordinator and Org staff views without logging in.

## Data model (inputs and outputs)

Field names are proposed and must be agreed with Zi Xiang and Darrius.

| Entity | Key fields | Jasper |
|---|---|---|
| Person | id, display_name, aliases, block, unit, languages, consent_status | Reads, creates for new cases |
| Report | id, channel, language, audio_ref, transcript, summary_en, reporter_type, received_at, person_id, match_confidence | Owns |
| Signal | id, report_id, type, detail, severity_hint, observed_at | Owns |
| Case | id, person_id, status, created_at | Creates, links reports |
| AuditEvent | id, case_id, actor, action, before, after, timestamp | Owns |

Signal types (proposed): no_sighting, utility_cutoff, missed_checkin, hygiene_concern, health_concern, other.

**Output to Zi Xiang:** a Case with its linked Reports and Signals. **Input:** raw voice, text or feed events.

## AI usage (Qwen)

- **Speech to text and language detection:** transcribe Mandarin, Malay, Tamil, dialects and English. Which speech model to use through Model Studio is to be confirmed.
- **Summary:** a short English summary of each report, with the original language kept.
- **Signal extraction:** Qwen returns signals as structured JSON using the signal types above.
- **Match explanation:** name and address matching starts deterministic (normalised names, fuzzy match, block and unit). Qwen is used only for tie-breaks across languages and scripts, and to write the "why these match" text. This keeps matching checkable and avoids using AI where rules work.

## Interfaces with other members

- **To Zi Xiang:** a reconciled Case with Signals and match confidence.
- **From Darrius:** the multilingual text report form submits Reports into this pipeline.
- **Shared with Darrius:** one Qwen prompt and language-handling module.
- **All:** the AuditEvent log, the demo seed data and the role switcher.

## Risks and open questions

- **Wrong merge:** merging two different seniors is the worst failure. Never auto-merge below the high-confidence threshold, and always keep the merge reversible and logged.
- **Dialect and mixed-language accuracy:** transcripts will have errors. Show the transcript and let the reporter correct it.
- **Invented signals:** Qwen may add details that were not said. Require every signal to cite the part of the transcript it came from.
- **Name matching across scripts:** Chinese, Malay, Tamil and English spellings of one name. Needs a test set in the seed data.
- **Open questions:** Which speech model? What confidence thresholds for auto-link and review? How many synthetic seniors and reports are needed for a convincing demo?

## Out of scope

- Real telephony, SMS, WhatsApp or live utility feeds. Use uploads and seeded events.
- Real personal data of any kind. Synthetic data only.
- Full dialect coverage. Demo a few representative languages.
- Login and production security. The demo role switcher is enough.
