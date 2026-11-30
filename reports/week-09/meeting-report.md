# Week 9 meeting report

`SPRINT-09`'s Sprint Review. [The script](meeting-script.md).

## Metadata

- **Date:** not held. The review was planned for 2026-11-28; the `Customer` cancelled it that morning because he was travelling, and could not join a call on 2026-11-29.
- **Duration:** none.
- **Present:** nobody; there was no meeting.
- **Presented:** nothing. [The script](meeting-script.md) was written for the review and is unchanged.
- **Recording:** none.
- **Transcript publication:** not asked; there was no meeting.
- **Quoting by role:** not asked, so the `Customer`'s Telegram messages are paraphrased here, not quoted.
- **Customer messages (Telegram):** on **2026-11-28** he sent three messages in the morning while travelling — at **08:42** he asked the team to run the usability study with someone other than himself and to show him that report as the `Customer`; at **08:48** he cancelled the review planned for that day; at **08:50** he said he would reinstall the app and give an honest opinion as a user. (On **2026-11-21** at **07:20** he had already said he could not meet and asked for updates via Telegram; that cancellation belongs to Week 8.)

## Previous action points

The two actions from [the Week 8 report](../week-08/meeting-report.md#action-points) and the four carry-overs from [Week 7](../week-07/meeting-report.md#action-points) that Week 8 reported again.

| Action | Outcome | Decision |
| --- | --- | --- |
| Send the `Customer` the written Sprint 8 update, with the link to the `UT-01` questionnaires and six questions — sirjaey, due 2026-11-21 ([Week 8](../week-08/meeting-report.md#action-points)) | **Done on 2026-11-21.** After his Telegram message that morning asking for updates there, the Sprint 8 update went to him on Telegram in the shape described in [the Week 8 report](../week-08/README.md#customer-meeting). | — |
| Record his replies, add a `DEC-nnn` for each decision they contain, and report both in Week 9 — sirjaey, due 2026-11-28 ([Week 8](../week-08/meeting-report.md#action-points)) | **Partly done.** His Telegram message at **08:42** on 2026-11-28 produced [`DEC-041`](../../docs/decisions.md#dec-041). The other questions in [Week 8's open questions](../week-08/meeting-report.md#open-questions) and [Week 7's](../week-07/meeting-report.md#open-questions) had not been answered when this report was written. | [`DEC-041`](../../docs/decisions.md#dec-041) for the usability-participation answer only |
| Retest on the build that carries the three interface changes, and send the run report as JSON — `Customer`, due 2026-11-21 ([Week 7](../week-07/meeting-report.md#action-points)) | **Outstanding.** No run report has arrived. At **08:50** on 2026-11-28 on Telegram he said he would reinstall the app, try to use it, and do his best to give an honest opinion as a user; that is not the JSON export this action asked for. | — |
| Establish why the pocket session failed on a Pixel 8, and fix it or record it as a constraint — sirjaey, due 2026-11-21 ([Week 7](../week-07/meeting-report.md#action-points)) | **Partly done; [#219](https://github.com/Running-Coach-App/running-coach-app/issues/219) stays open.** Still not reproduced on a Pixel 8. The volume-key limitation from [#220](https://github.com/Running-Coach-App/running-coach-app/issues/220) is explained; the pocket failure as a whole is not. | — |
| Sample the location fix against a step detector per `DEC-035`, and measure the battery before and after — sirjaey, due 2026-11-21 ([Week 7](../week-07/meeting-report.md#action-points)) | **Not done.** [#222](https://github.com/Running-Coach-App/running-coach-app/issues/222) is open and unstarted. | — |
| Send the `UT-01` pre-test and post-test questionnaires to the `Customer` — ObeTech1, due 2026-11-19 ([Week 7](../week-07/meeting-report.md#action-points)) | **Partly done.** The questionnaires were linked in the Sprint 8 written update on 2026-11-21. On 2026-11-28 he declined to fill them in as a counted respondent; three sessions with other runners ran on 2026-11-29 and 2026-11-30 per [the Week 9 report](README.md#usability-test). [#255](https://github.com/Running-Coach-App/running-coach-app/issues/255) still owns showing him the report per [`DEC-041`](../../docs/decisions.md#dec-041). | [`DEC-041`](../../docs/decisions.md#dec-041) |

## Previous open questions

| Question | Answer | Decision |
| --- | --- | --- |
| Is a signed release build, with no internet permission, the build he wants to install from now on? ([Week 8](../week-08/meeting-report.md#open-questions)) | **Not answered in writing.** The team published [`v0.6.1`](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.6.1) and [`v0.6.2`](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.6.2) as signed release builds; [#248](https://github.com/Running-Coach-App/running-coach-app/issues/248) still waits for his explicit `DEC-nnn`. | — |
| Is his own `UT-01` session counted with the bias recorded, or run as a practice round? ([Week 8](../week-08/meeting-report.md#open-questions)) | Answered on Telegram at **08:42** on 2026-11-28: neither counted nor practice. He asked someone else to try the app and go through the usability study; as the one who proposed the features he considers himself too biased. In his `Customer` role he wants the team's report from real users, to see whether the ideas are right or wrong, which direction to take, and whether the project has merit at all. | [`DEC-041`](../../docs/decisions.md#dec-041) |
| Does he know anyone outside the course who runs and could give the team forty minutes? ([Week 8](../week-08/meeting-report.md#open-questions)) | **Not answered** when this report was written. His **08:42** message asked the team to find other participants; it did not name anyone. | — |
| When can his `UT-01` session be held? ([Week 8](../week-08/meeting-report.md#open-questions)) | Closed by the answer above: there is no session of his to hold. | [`DEC-041`](../../docs/decisions.md#dec-041) |
| Did he retest and export the run report, and will he send the JSON? ([Week 8](../week-08/meeting-report.md#open-questions)) | **Not answered** on the JSON. At **08:50** on Telegram he promised reinstall and an honest user opinion, not the export shape [#223](https://github.com/Running-Coach-App/running-coach-app/issues/223) needs. | — |
| Is three minutes still the right default stats interval? ([Week 8](../week-08/meeting-report.md#open-questions)) | **Not answered** when this report was written. | — |
| Should the product save the text the recogniser heard, for debugging? ([Week 7](../week-07/meeting-report.md#open-questions)) | **Not answered.** | — |
| Do usage and crash records go to the campus collector, and how does that fit `DEC-031` and `QR-08`? ([Week 7](../week-07/meeting-report.md#open-questions)) | **Partly answered by evidence, not by him.** The signed release on the GitHub releases page has no `INTERNET` permission and uploads nothing. The campus `main-debug` build can upload when usage data is on and a collector address is compiled in; that path is documented in [the Week 8 report](../week-08/README.md#summary). His view on whether that split is acceptable is still open. | — |
| Should the coach listen only while the phone thinks the runner is moving? ([Week 7](../week-07/meeting-report.md#open-questions)) | **Not answered.** | — |
| Where do the usability participants come from, if nobody will run outdoors in the host city? ([Week 7](../week-07/meeting-report.md#open-questions)) | **Not answered** when this report was written. | — |
| Is a wearable the product's real home? ([Week 7](../week-07/meeting-report.md#open-questions)) | **Not answered.** | — |
| The six carried from Week 6: the presets, professional runners, heart rate, the platform recogniser, the export shape, and whether `TOS-02` should be reset ([Week 7](../week-07/meeting-report.md#open-questions)) | **Not answered** as a block when this report was written. Profile export of `events.jsonl` now exists ([#275](https://github.com/Running-Coach-App/running-coach-app/pull/275)), which bears on the export-shape question, but no `DEC-nnn` from him closes it. | — |

## Summary

- The Sprint 9 review did not take place. On Telegram at **08:48** on 2026-11-28 the `Customer` cancelled while still travelling; the sprint deadline on 2026-11-29 had no call either, so no acceptance test was run with him.
- Eight minutes earlier, at **08:42**, he asked the team to have someone other than himself try the app and complete the usability study. He was the one who proposed the features and considers himself biased; in his `Customer` role he wants the team's report from real users, to judge whether the ideas are right or wrong, which direction to take, and whether the project has merit. That is [`DEC-041`](../../docs/decisions.md#dec-041).
- Two minutes later, at **08:50**, he said he would reinstall the app, try to use it, and do his best to give an honest opinion as a user. That is separate from the counted `UT-01` study and from the JSON run export the Week 7 action point still asks for.

## User acceptance tests

None were run with the `Customer` watching. The review did not take place, so no pass or fail verdict exists for [`UAT-01` to `UAT-03`](../../docs/user-acceptance-tests.md#the-tests). Each test's `SPRINT-09` column links [the missing-review record](README.md#deviations); there is no run row and no `DEC-nnn` per test, because no test was executed.

## Decisions

One decision from the `Customer`'s Telegram message at **08:42** on 2026-11-28:

| DEC | What it decides |
| --- | --- |
| [`DEC-041`](../../docs/decisions.md#dec-041) | He does not take part in `UT-01` as a counted respondent; the team runs sessions with other runners and shows him that report. |

No other `DEC-nnn` came from him this sprint. Questions that would have produced one — signed release as the default install ([#248](https://github.com/Running-Coach-App/running-coach-app/issues/248)), the default stats interval, handoff expectations — stay in [`## Open questions`](#open-questions).

## Action points

None was agreed with the `Customer`, because there was no meeting. His Telegram messages on 2026-11-28 settled [`DEC-041`](../../docs/decisions.md#dec-041) and promised a user opinion after reinstalling; those are recorded under [`## Summary`](#summary) and [`## Previous open questions`](#previous-open-questions), not as new team actions. Open follow-up stays in [`## Open questions`](#open-questions) below.

| Action | Owner | Due |
| --- | --- | --- |

## Open questions

Still open when this report was written. The first five repeat [Week 8's questions](../week-08/meeting-report.md#open-questions) that had not been answered yet; script question 9 is partly answered from Telegram at **08:42** on 2026-11-28. Script questions 12–14 on handoff expectations were not asked because the review did not take place; they are not duplicated here.

| Question | What it would change | Follow-up |
| --- | --- | --- |
| Is a signed release build the build he wants from the releases page? | Whether [#248](https://github.com/Running-Coach-App/running-coach-app/issues/248) closes with a customer `DEC-nnn` and what the README tells installers | Carried |
| Does he know anyone outside the course who runs and could give forty minutes? | Whether `UT-01` reaches three sessions; [#255](https://github.com/Running-Coach-App/running-coach-app/issues/255) | Carried |
| Will he send the JSON run export from Profile? | [#223](https://github.com/Running-Coach-App/running-coach-app/issues/223) and acceptance of [#168](https://github.com/Running-Coach-App/running-coach-app/issues/168)'s shape | Carried |
| Is three minutes still the right default stats interval? | The default on the Profile screen | Carried |
| What would he need to see from usability sessions with other runners to judge direction? (script question 9) | **Partly answered:** the `UT-01` report from other users, to judge whether ideas are right or wrong, direction, and merit. Still open: how much analysis the customer wants beyond that report | Carried |

The Week 7 carried questions in [`## Previous open questions`](#previous-open-questions) that are not answered there remain open.

## Disagreements

None recorded; there was no meeting to disagree in.
