# Week 09 report

## Project

**Running Coach App**, team 4. An Android app that speaks a runner's time, pace, and distance while the phone stays in a pocket, and answers a spoken question about the current run. Everything it records stays on the phone.

- Repository: <https://github.com/Running-Coach-App/running-coach-app>
- Documentation site: <https://running-coach-app.github.io/running-coach-app/>

## Summary

**The Sprint 9 increment is `REL-09`, released as [`v0.6.2`](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.6.2).** Nothing a runner sees changed since `v0.6.1`. The sprint delivered the plan, the three acceptance tests, the release on Gradle 9.9.2, and the first counted usability sessions with runners other than the `Customer`.

- **Acceptance tests:** [`UAT-01` to `UAT-03`](../../docs/user-acceptance-tests.md#the-tests) were defined before the review, and none has a `SPRINT-09` result: **the Sprint 9 review did not take place.** On Telegram at **08:48** on 2026-11-28 the `Customer` cancelled while travelling and could not join on 2026-11-29 ([Deviations](#deviations)). No build was reviewed with him; the released tag is `v0.6.2`.
- **Customer (Telegram, 2026-11-28):** at **08:42** he asked the team to run `UT-01` with someone other than himself and to show him that report as the `Customer` ([`DEC-041`](../../docs/decisions.md#dec-041)); at **08:50** he said he would reinstall the app and send an honest opinion as a user. That is separate from the counted study below.
- **Usability:** `UT-01` ran with four participants, three counted, with a mean SUS of 87.5 (`n=3`). One `Major` finding: the speaking-speed setting is hard to find ([the results](../../docs/usability-tests/ut-01/results.md)). No observer's sheet was kept, so `QR-09` stays `Not verified`.
- **Quality and threshold:** five quality checks pass and two have no result ([below](#quality-plan-results)); [`TOS-03`](../../docs/threshold-of-success.md#tos-03) is `Achieved` on its existing evidence.
- **Handoff preparation:** [below](#handoff-preparation). What the `Customer` expects is partly on Telegram; deliverables, access, and refusal criteria from the script were not asked.
- **Velocity:** planned 13, actual 0. Neither story was accepted without a review ([`SPRINT-09`](../../docs/project-plan.md#sprint-09)).

This report is the repository artifact for **Assignment 9** (Submission 9). The course hard deadline was **Sunday 29 November 2026, 23:59**; see [deviation 2](#deviations).

Links: [meeting report](meeting-report.md) · [retrospective](sprint-retrospective.md) · [UAT record](../../docs/user-acceptance-tests.md) · [`REL-09`](../../docs/project-plan.md#rel-09) · [AI usage](ai-usage.md).

## Usability test

[`UT-01`](../../docs/usability-tests/ut-01/README.md) ran on 2026-11-29 and 2026-11-30, a sprint later than planned. The record is [`results.md`](../../docs/usability-tests/ut-01/results.md), and this is its summary.

- **Sessions:** three counted, [`P-01`](../../docs/usability-tests/ut-01/sessions/P-01.md), [`P-03`](../../docs/usability-tests/ut-01/sessions/P-03.md) and [`P-04`](../../docs/usability-tests/ut-01/sessions/P-04.md). `P-02` is retired as outside the participant profile.
- **SUS and SEQ**, `n=3`: SUS mean 87.5, median 90. Median SEQ of 6 for the pocket session, 6 for finding what the coach said, and 1 for making the coach speak more slowly.
- **Not observed:** no observer's sheet was kept, so task outcomes, times, hints and pocket-exit counts were not recorded, and there is no instrumentation comparison.
- **Findings and triage:** [Finding 1](../../docs/usability-tests/ut-01/results.md#finding-1), `Major`, is [#303](https://github.com/Running-Coach-App/running-coach-app/issues/303), scheduled in `SPRINT-09`. [Finding 2](../../docs/usability-tests/ut-01/results.md#finding-2) ([#304](https://github.com/Running-Coach-App/running-coach-app/issues/304)) and [Finding 3](../../docs/usability-tests/ut-01/results.md#finding-3) ([#305](https://github.com/Running-Coach-App/running-coach-app/issues/305)) are `Minor` and in the backlog. [Finding 4](../../docs/usability-tests/ut-01/results.md#finding-4) has no issue, with the reason.
- **Conclusion:** the three runners rated the product usable and would use it again, but whether a runner completes the pocket session without help was not observed.
- **`QR/QRT` result:** [`QR-09 QRT-01`](../../docs/quality-requirements/qr/QR-09.md#qrt-01) stays `Not verified` and moves to `SPRINT-10`.
- **Private data:** the raw sheets, the consent records and the identity mapping are in the private usability-data repository named in the Moodle submission, not here.

## Quality plan results

The record is [the Quality Requirement Testing Plan](../../docs/project-plan.md#quality-requirement-testing-plan).

| QR | QRT | Result | Last checked |
| --- | --- | --- | --- |
| [QR-01](../../docs/quality-requirements/qr/QR-01.md) | [QR-01 QRT-01](../../docs/quality-requirements/qr/QR-01.md#qrt-01) | Passes | `SPRINT-05` |
| [QR-02](../../docs/quality-requirements/qr/QR-02.md) | [QR-02 QRT-01](../../docs/quality-requirements/qr/QR-02.md#qrt-01) | Passes | `SPRINT-05` |
| [QR-05](../../docs/quality-requirements/qr/QR-05.md) | [QR-05 QRT-01](../../docs/quality-requirements/qr/QR-05.md#qrt-01) | Passes | `SPRINT-06` |
| [QR-06](../../docs/quality-requirements/qr/QR-06.md) | [QR-06 QRT-01](../../docs/quality-requirements/qr/QR-06.md#qrt-01) | Passes | `SPRINT-07` |
| [QR-08](../../docs/quality-requirements/qr/QR-08.md) | [QR-08 QRT-01](../../docs/quality-requirements/qr/QR-08.md#qrt-01) | Passes | `SPRINT-07` |
| [QR-07](../../docs/quality-requirements/qr/QR-07.md) | [QR-07 QRT-01](../../docs/quality-requirements/qr/QR-07.md#qrt-01) | Not verified | None |
| [QR-09](../../docs/quality-requirements/qr/QR-09.md) | [QR-09 QRT-01](../../docs/quality-requirements/qr/QR-09.md#qrt-01) | Not verified | None |

No check has failed, and none has been dropped. The two `Not verified` rows have no result: `QR-07`'s test has not run, and `QR-09`'s ran without the main-task outcomes it is measured on. Both move to `SPRINT-10`.

## Threshold review

| Goal | Observed result or evidence | Status after the review |
| --- | --- | --- |
| [TOS-03](../../docs/threshold-of-success.md#tos-03) | A session on 2026-11-19 on a Xiaomi `2409BRN2CA` answered six spoken questions on the phone, with no network permission in the build ([Week 8 report](../week-08/README.md#threshold-review)). Status moved to `Achieved` in [#301](https://github.com/Running-Coach-App/running-coach-app/pull/301) at sprint close | `Achieved` |

## Handoff preparation

**What the `Customer` expects to receive** is partly recorded on Telegram; see [the meeting report](meeting-report.md#summary). He asked for the `UT-01` report from real users ([`DEC-041`](../../docs/decisions.md#dec-041)) and said he would reinstall the app and send an honest opinion as a user. The script's handoff questions (deliverables, access, refusal criteria) were not asked because the review did not take place; they are **not** answered in this Submission 9 record.

**Ready for handoff**

| Item | Evidence |
| --- | --- |
| Public repository and documentation site | `main` at [`edff6c1`](https://github.com/Running-Coach-App/running-coach-app/commit/edff6c1); [GitHub Pages](https://running-coach-app.github.io/running-coach-app/) |
| Signed release installable without the campus network | [`v0.6.2`](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.6.2) ([`REL-09`](../../docs/project-plan.md#rel-09)), workflow [#273](https://github.com/Running-Coach-App/running-coach-app/pull/273) |
| Campus deploy path for the debug build the VM pulls | `main-debug` release + [#272](https://github.com/Running-Coach-App/running-coach-app/pull/272) |
| Acceptance test definitions | [`docs/user-acceptance-tests.md`](../../docs/user-acceptance-tests.md) |
| On-device record export for diagnosing a run | [#275](https://github.com/Running-Coach-App/running-coach-app/pull/275) |
| Sprint 9 meeting record (review missing) | [meeting report](meeting-report.md), [script](meeting-script.md), [this deviation](#deviations) |
| Threshold `TOS-03` | [`docs/threshold-of-success.md#tos-03`](../../docs/threshold-of-success.md#tos-03) |

**Still missing** for a complete handoff (backlog or later sprint; not closed in Submission 9):

| Gap | Tracker |
| --- | --- |
| Checked `UAT-01` to `UAT-03` with recorded pass or fail | [#286](https://github.com/Running-Coach-App/running-coach-app/issues/286)–[#288](https://github.com/Running-Coach-App/running-coach-app/issues/288); run tables empty in [`user-acceptance-tests.md`](../../docs/user-acceptance-tests.md) |
| `UT-01` report shown to the `Customer` per [`DEC-041`](../../docs/decisions.md#dec-041); observer sheet so `QR-09` can close | [`results.md`](../../docs/usability-tests/ut-01/results.md); [#255](https://github.com/Running-Coach-App/running-coach-app/issues/255) |
| `Customer`'s answers on deliverables, access, and refusal at handoff | Not asked; see [open questions](meeting-report.md#open-questions) |
| `Customer` `DEC-nnn` on signed release vs campus debug ([#248](https://github.com/Running-Coach-App/running-coach-app/issues/248)) | Carried open question |
| Pixel 8 pocket session ([#219](https://github.com/Running-Coach-App/running-coach-app/issues/219)) | Open |
| Stationary distance criterion ([#251](https://github.com/Running-Coach-App/running-coach-app/issues/251)) | Open |
| Battery / step-detector sampling ([#222](https://github.com/Running-Coach-App/running-coach-app/issues/222)) | Open |
| Location QR check on hardware | `QR-07` |
| `US-01` / `US-04` acceptance on the `Customer`'s retest | Unscheduled stories; blocked on JSON or written opinion ([#223](https://github.com/Running-Coach-App/running-coach-app/issues/223)) |

## Coverage

| Deliverable | Where |
| --- | --- |
| Sprint plan | [`docs/project-plan.md#sprint-09`](../../docs/project-plan.md#sprint-09) and [`docs/project-plan.md#sprint-10`](../../docs/project-plan.md#sprint-10) |
| UAT record | [`docs/user-acceptance-tests.md`](../../docs/user-acceptance-tests.md) |
| Sprint 9 UAT run | [`reports/week-09/meeting-report.md#user-acceptance-tests`](meeting-report.md#user-acceptance-tests) |
| `REL-09` | [`docs/project-plan.md#rel-09`](../../docs/project-plan.md#rel-09), the GitHub release and the released changelog section |
| Meeting script | [`reports/week-09/meeting-script.md`](meeting-script.md) |
| Meeting report | [`reports/week-09/meeting-report.md`](meeting-report.md) |
| Meeting transcript | [`reports/week-09/meeting-transcript.md`](meeting-transcript.md) |
| Sprint retrospective | [`reports/week-09/sprint-retrospective.md`](sprint-retrospective.md) |
| AI usage | [`reports/week-09/ai-usage.md`](ai-usage.md) |
| Usability results | [`docs/usability-tests/ut-01/results.md`](../../docs/usability-tests/ut-01/results.md) |

## Contribution

| Member | Work this sprint |
| --- | --- |
| sirjaey | Authored [#296](https://github.com/Running-Coach-App/running-coach-app/pull/296), [#297](https://github.com/Running-Coach-App/running-coach-app/pull/297), [#298](https://github.com/Running-Coach-App/running-coach-app/pull/298), [#300](https://github.com/Running-Coach-App/running-coach-app/pull/300), [#301](https://github.com/Running-Coach-App/running-coach-app/pull/301), [#302](https://github.com/Running-Coach-App/running-coach-app/pull/302), [#306](https://github.com/Running-Coach-App/running-coach-app/pull/306), [#307](https://github.com/Running-Coach-App/running-coach-app/pull/307) and this report; cut `v0.6.2` |
| ObeTech1 | Reviewed and merged [#296](https://github.com/Running-Coach-App/running-coach-app/pull/296), [#297](https://github.com/Running-Coach-App/running-coach-app/pull/297), [#298](https://github.com/Running-Coach-App/running-coach-app/pull/298), [#300](https://github.com/Running-Coach-App/running-coach-app/pull/300), [#301](https://github.com/Running-Coach-App/running-coach-app/pull/301) and [#284](https://github.com/Running-Coach-App/running-coach-app/pull/284) |
| Ezekiel-Gadzama | Reviewed and merged [#302](https://github.com/Running-Coach-App/running-coach-app/pull/302); [meeting report](meeting-report.md) ([#289](https://github.com/Running-Coach-App/running-coach-app/issues/289)), [handoff preparation](#handoff-preparation) ([#290](https://github.com/Running-Coach-App/running-coach-app/issues/290)), [retrospective](sprint-retrospective.md) ([#294](https://github.com/Running-Coach-App/running-coach-app/issues/294)), and [`DEC-041`](../../docs/decisions.md#dec-041) |

## Repository evidence

Merged into `main` this sprint: [#284](https://github.com/Running-Coach-App/running-coach-app/pull/284), [#296](https://github.com/Running-Coach-App/running-coach-app/pull/296), [#297](https://github.com/Running-Coach-App/running-coach-app/pull/297), [#298](https://github.com/Running-Coach-App/running-coach-app/pull/298), [#300](https://github.com/Running-Coach-App/running-coach-app/pull/300), [#301](https://github.com/Running-Coach-App/running-coach-app/pull/301) and [#302](https://github.com/Running-Coach-App/running-coach-app/pull/302), then this report's pull requests.

The checks on `main`: [link check](https://github.com/Running-Coach-App/running-coach-app/actions/workflows/lychee.yml?query=branch%3Amain), [Markdown check](https://github.com/Running-Coach-App/running-coach-app/actions/workflows/markdown.yml?query=branch%3Amain), [workflow lint](https://github.com/Running-Coach-App/running-coach-app/actions/workflows/actionlint.yml?query=branch%3Amain), [Android build](https://github.com/Running-Coach-App/running-coach-app/actions/workflows/android.yml?query=branch%3Amain), [docs](https://github.com/Running-Coach-App/running-coach-app/actions/workflows/docs.yml?query=branch%3Amain) and [the signed release](https://github.com/Running-Coach-App/running-coach-app/actions/workflows/release.yml?query=branch%3Amain). The release run for `v0.6.2` is [run 46498093331](https://github.com/Running-Coach-App/running-coach-app/actions/runs/46498093331).

## Deviations

1. **The Sprint 9 review did not take place.** On Telegram at **08:48** on 2026-11-28 the `Customer` cancelled while travelling, and could not join a call on 2026-11-29, the sprint and Assignment 9 hard deadline (Sunday 29 November 2026, 23:59). No other date fell inside the review window. So no acceptance test was run with him: [`UAT-01` to `UAT-03`](../../docs/user-acceptance-tests.md#the-tests) have no `SPRINT-09` result, no `DEC-nnn` records a run, and [`REL-09`](../../docs/project-plan.md#rel-09) lists no checked UAT. [Assignment 9](https://github.com/inno-itpd/itpd/blob/33e889a8617d04a1c31c4ab395c75cf15224ad4e/assignments/assignment-9.md#submission-procedure) allows Submission 9 with this missing-review record.

2. **Submission 9 is late, with permission.** The deadline was 2026-11-29 at 23:59; the instructor extended it to 2026-11-30 at 23:59 at the team's request.
3. **`UT-01` ran a sprint late, and its sessions were not observed to the protocol.** The sessions were planned for `SPRINT-08` and ran on 2026-11-29 and 2026-11-30. No observer's sheet was kept, so `QR-09` has no result. One of four participants was outside the profile and is not counted.
4. **Neither story was accepted**, because no acceptance test ran: actual velocity is 0 against 13 planned.

## Privacy

No private-only material was committed to the repository. The usability participants appear only by code; their sheets, consent records and identity mapping are in the private repository named in the Moodle submission. Customer Telegram messages are paraphrased in [the meeting report](meeting-report.md), not quoted.
