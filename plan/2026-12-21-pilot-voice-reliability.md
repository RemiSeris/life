# From pendant speech to a verifiable result [DRAFTING]

Created: 2026-12-21
Updated: 2026-12-21
Branch: t3/pilot-voice-investigation
Baseline: 19a8b2c849 (development), 392c79706e (v0.14.0). Installed versions unknown.

A person who speaks to Life should know what it heard, what it accepted, what actually happened and how to recover. Keep background speech private and inert. Scope is investigation and a fix plan. No firmware change, replay of personal requests, or live writes.

## Findings to investigate

Sanitized observations from five screens. Displayed answers are evidence of what Life said. They cannot establish which tools ran or why. All examples below describe behavior, with no private recordings or identifiers.

| ID | Symptom or risk |
| --- | --- |
| 01 | An Omi CV1 on 3.0.21 shows a wireless update dead end with no reason or support path. |
| 02 | Three requests recovered from audio were reported as never started. Their original wake and speaker decisions are unknown. |
| 03 | A subsequent explicit request to start all three got another status recap. |
| 04 | Life promised a timed reminder in ChatGPT without a visible scheduling receipt. Delivery unknown. |
| 05 | Repeated tentative speaker matches during multi-speaker conversation. |
| 06 | No visible outcome or recovery for missed requests. |
| 07 | A request for settings and diagnostic help ends in a generic failure. |
| 08 | Life gave an explanation for the misses without showing evidence. |
| 09 | Unrelated speech surrounds the actual request in a single ask. |
| 10 | Fragmented and repetitive speech, punctuation-only turns, possible place-name substitutions. |
| 11 | No way in the exchange to distinguish work that was understood, assigned, started, blocked or finished. |
| 12 | Answers switch language mid-exchange. Preference unknown. |
| 13 | Live sync and empty queue labels compete. The same reminder reaches both the transcript and chat. No proof of clock drift here. |
| 14 | An open-ended recording loss warning gives no clear point when the user can leave. |
| 15 | Speaker similarity percentages give neither an explanation nor an action. |
| 16 | Firmware and warning text dominate the screen. Check readability, controls and scrolling at large text sizes. |

## Milestones

- [x] Record findings · Save a private-data-free inventory.
- [ ] Investigate · Trace voice, execution, reminders, diagnostics and the pendant against shipped and development code.
- [ ] Plan · Reconcile overlapping work, priorities, prerequisites, risks and regression checks.
- [ ] Review · Independently challenge the plan before any implementation.

Next action is read-only investigation. No proposed mechanism is yet a confirmed incident cause.
