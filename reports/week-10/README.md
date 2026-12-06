# Week 10 report

Team 4 · Running Coach App · the final report and Submission 10's repository artifact. The hard deadline is Sunday 6 December 2026, 23:59.

## Summary

- **The MVP** is a voice coach for Android that a runner uses with the phone locked in a pocket. It speaks time, pace and distance on a cadence the runner sets, gives effort cues in an interval session, answers a question asked aloud about the run, and stops on "Stop". Every run stays on the phone, with no server and no account. It is released as [`REL-10`](../../docs/project-plan.md#rel-10), the signed build [`v0.6.3`](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.6.3).
- **The handoff did not take place as a meeting.** On Telegram on 2026-12-04 the `Customer` said he saw no need for another meeting after the final presentation and after seeing the final application ([`DEC-042`](../../docs/decisions.md#dec-042)). The handoff package was prepared and is on `main`; his acceptance of it is **pending**.
- **Acceptance tests:** `UAT-01` to `UAT-03` were **not run** on `v0.6.3`, because there was no session to run them in ([deviation 1](#deviations)). No test has a recorded result in either final sprint.
- **Open work** stays open and unscheduled on the [Issues page](https://github.com/Running-Coach-App/running-coach-app/issues), with its priority kept. The largest items are the pocket failure on a Pixel 8, the battery cost, GPS drift on a still phone, and the two stories `US-01` and `US-04`, which no review accepted.
- **Frozen product state:** product code is frozen at the `v0.6.3` tag, commit [`91bc5be`](https://github.com/Running-Coach-App/running-coach-app/commit/91bc5be79642bbd9f92bca8e0748762a24f7e693). Everything merged after it is documentation, reports and the changelog.

## Handoff results

The package is [`handoff.md`](../../handoff.md). It links the Week 9 handoff preparation, the release, the setup and deployment instructions, the limitations and the Issues page.

| What | Result |
| --- | --- |
| Released build | [`v0.6.3`](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.6.3), protected tag on commit `91bc5be`, published 2026-12-05 with the signed `app-release.apk` |
| Tested build | **None.** No acceptance test ran on any build at the handoff, so there is no tested tag or commit to report |
| Deployed build | On 2026-12-06 the campus VM served `v0.6.3`'s signed `app-release.apk`, with a SHA-256 matching the release asset, and it installed and ran on a phone on the university network. The VM was shut down the same day after that check ([#321](https://github.com/Running-Coach-App/running-coach-app/issues/321)) |
| Sprint 10 session | [Meeting report](meeting-report.md), recording the missing session, the earlier action points and open questions, and [the UAT outcomes](meeting-report.md#user-acceptance-tests) |
| `Customer`'s handoff decision | **Pending.** [`DEC-042`](../../docs/decisions.md#dec-042) records the declined meeting, not an acceptance or a refusal |

## Threshold of success results

| Goal | Status | Final observed result |
| --- | --- | --- |
| [TOS-01](../../docs/threshold-of-success.md#tos-01) | Achieved (recorded as `Met`) | The `Customer` gave a verdict on each of `US-01` to `US-04` at the Week 3 meeting, from description, in `DEC-010` to `DEC-016` |
| [TOS-03](../../docs/threshold-of-success.md#tos-03) | Achieved | On 2026-11-19, six questions asked aloud through a locked screen on a Xiaomi `2409BRN2CA` were all answered on the phone, with no network permission in the build |
| [TOS-02](../../docs/threshold-of-success.md#tos-02) | Missed | By the end of Week 5 nobody outside the team had followed the setup page and finished a pocket session |

No goal is `Open` and none was `Dropped`.

## Coverage

| Deliverable | Where |
| --- | --- |
| Sprint plan | [`docs/project-plan.md#sprint-10`](../../docs/project-plan.md#sprint-10) |
| UAT re-run | [`docs/user-acceptance-tests.md`](../../docs/user-acceptance-tests.md#the-tests), whose `SPRINT-10` cells link the missing-handoff declaration in [deviation 1](#deviations); [the meeting report's UAT section](meeting-report.md#user-acceptance-tests) |
| `REL-10` | [`docs/project-plan.md#rel-10`](../../docs/project-plan.md#rel-10), [the GitHub release](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.6.3), [the tagged source](https://github.com/Running-Coach-App/running-coach-app/tree/v0.6.3) and [the released changelog section](../../CHANGELOG.md#063---2026-12-05) |
| Project reflection | [`reflection.md`](reflection.md) |
| User-facing README | [`README.md`](../../README.md) |
| Final repository state | [Closed milestones](https://github.com/Running-Coach-App/running-coach-app/milestones?state=closed), [open issues](https://github.com/Running-Coach-App/running-coach-app/issues), [merged pull requests](https://github.com/Running-Coach-App/running-coach-app/pulls?q=is%3Apr+is%3Amerged) with [none open](https://github.com/Running-Coach-App/running-coach-app/pulls) |
| Meeting script | [`meeting-script.md`](meeting-script.md) |
| Meeting report | [`meeting-report.md`](meeting-report.md), with the missing handoff declared in [deviation 1](#deviations) |
| Meeting transcript | None: there was no meeting to record, so no transcript exists ([meeting report metadata](meeting-report.md#metadata)) |
| Sprint retrospective | [`sprint-retrospective.md`](sprint-retrospective.md) |
| AI usage | [`ai-usage.md`](ai-usage.md) |
| Repository evidence | Sprint 10 pull requests [#322](https://github.com/Running-Coach-App/running-coach-app/pull/322) to [#327](https://github.com/Running-Coach-App/running-coach-app/pull/327); checks on `main`: [Link check](https://github.com/Running-Coach-App/running-coach-app/actions/workflows/lychee.yml?query=branch%3Amain), [Markdown check](https://github.com/Running-Coach-App/running-coach-app/actions/workflows/markdown.yml?query=branch%3Amain), [Workflow lint](https://github.com/Running-Coach-App/running-coach-app/actions/workflows/actionlint.yml?query=branch%3Amain), [Android build](https://github.com/Running-Coach-App/running-coach-app/actions/workflows/android.yml?query=branch%3Amain), [Security scan](https://github.com/Running-Coach-App/running-coach-app/actions/workflows/scan.yml?query=branch%3Amain) and [the `v0.6.3` release build](https://github.com/Running-Coach-App/running-coach-app/actions/workflows/release.yml) |

## Contribution

| Member | Work this sprint |
| --- | --- |
| sirjaey | Sprint 10 plan and README rewrite ([#322](https://github.com/Running-Coach-App/running-coach-app/pull/322)); cut `v0.6.3` ([#323](https://github.com/Running-Coach-App/running-coach-app/pull/323)) and recorded `REL-10` ([#324](https://github.com/Running-Coach-App/running-coach-app/pull/324)); this final report; the private usability-data deletion and the final repository state ([#318](https://github.com/Running-Coach-App/running-coach-app/issues/318)) |
| Ezekiel-Gadzama | [`handoff.md`](../../handoff.md), the meeting script and report, the UAT record, the retrospective and [`DEC-042`](../../docs/decisions.md#dec-042) ([#327](https://github.com/Running-Coach-App/running-coach-app/pull/327)); the campus VM check and shutdown ([#321](https://github.com/Running-Coach-App/running-coach-app/issues/321)) |
| ObeTech1 | The project reflection ([#326](https://github.com/Running-Coach-App/running-coach-app/pull/326)) and the AI usage report ([#325](https://github.com/Running-Coach-App/running-coach-app/pull/325)); reviewed and merged the Sprint 10 pull requests |

## Deviations

1. **The Sprint 10 review and handoff did not take place.** On Telegram on 2026-12-04 the `Customer` declined a further meeting, saying the final presentation and the final application he had seen were enough ([`DEC-042`](../../docs/decisions.md#dec-042)). The final-exam presentation on 2026-12-04 is not a customer meeting under the course rules, and `REL-10` did not exist yet on that day, so it does not stand in for the handoff. As a result, no build was tested at a handoff, and only the released build is identified [above](#handoff-results).
   - **`UAT-01`: Not run.** There was no session in which to run it.
   - **`UAT-02`: Not run.** There was no session in which to run it.
   - **`UAT-03`: Not run.** There was no session in which to run it.

   `**Checked UATs:**` in [`REL-10`](../../docs/project-plan.md#rel-10) is therefore `None`, and the [UAT index](../../docs/user-acceptance-tests.md#the-tests) links this declaration. The `Customer` has neither accepted nor refused the package; [`handoff.md`](../../handoff.md) records acceptance as pending.
2. **The Sprint 9 review also did not take place,** so neither final review ran. Submission 9 records why in its [missing-review declaration](https://github.com/Running-Coach-App/running-coach-app/blob/150ebaebfba9d9446e73707f8d739b26445b553c/reports/week-09/README.md#deviations).
3. **No story was accepted in the last two sprints.** `SPRINT-10`'s planned and actual velocity are both 0, because no story was scheduled. `US-01` and `US-04` stay in the unscheduled product backlog.
4. **The Week 9 AI usage report was completed after Submission 9.** Submission 9 contained [`reports/week-09/ai-usage.md`](../week-09/ai-usage.md) as an empty scaffold of headings. It was written in Sprint 10 ([#295](https://github.com/Running-Coach-App/running-coach-app/issues/295)), so the [Submission 9 snapshot](https://github.com/Running-Coach-App/running-coach-app/blob/150ebaebfba9d9446e73707f8d739b26445b553c/reports/week-09/ai-usage.md) still holds the empty file.

## Privacy

No private-only material was committed to this repository: no participant identity, no raw usability data, no recording, no VM address and no credential. The final report, the reflection, [`handoff.md`](../../handoff.md) and the UAT record carry only sanitized results and participant codes. The private usability data was deleted before this submission, as recorded in [`docs/usability-tests/ut-01/README.md`](../../docs/usability-tests/ut-01/README.md#consent-and-data), and the private values the `Customer` needs are in the Moodle wrapper only.
