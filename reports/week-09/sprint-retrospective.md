# SPRINT-09 retrospective

Held 2026-11-27, on the sprint that ran from 2026-11-22 through 2026-11-29.

## What Went Well

- **The acceptance tests were written before anyone asked for a verdict.** [`docs/user-acceptance-tests.md`](../../docs/user-acceptance-tests.md) defines `UAT-01` to `UAT-03` with steps, expected results, and empty run tables, so a pass or fail at the review would have been a record rather than an argument ([#286](https://github.com/Running-Coach-App/running-coach-app/issues/286), [#297](https://github.com/Running-Coach-App/running-coach-app/pull/297)). The Week 9 script turns each test into a closed question ([#288](https://github.com/Running-Coach-App/running-coach-app/issues/288)).
- **The customer gave a usability direction on Telegram in the same breath as cancelling the review.** On 2026-11-28 at 08:42 he asked for someone other than himself in the usability study and for that report as `Customer` evidence on merit and direction; at 08:48 he cancelled while travelling; at 08:50 he promised reinstall and an honest user opinion. The study participation part is [`DEC-041`](../../docs/decisions.md#dec-041), which removes the bias question that had blocked [#255](https://github.com/Running-Coach-App/running-coach-app/issues/255) since Week 8.
- **`REL-09` shipped as a honest release note.** [`v0.6.2`](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.6.2) says plainly that nothing a runner sees changed since `0.6.1` and that the tag carries documentation and the Gradle wrapper bump ([#302](https://github.com/Running-Coach-App/running-coach-app/pull/302)). The UAT doc is the runner-visible "added" line in the changelog.
- **Sprint 8 engineering carry-overs landed without replaying the review.** Export ([#275](https://github.com/Running-Coach-App/running-coach-app/pull/275)), history tests ([#276](https://github.com/Running-Coach-App/running-coach-app/pull/276)), campus VM pull ([#272](https://github.com/Running-Coach-App/running-coach-app/pull/272)), and signed tags ([#273](https://github.com/Running-Coach-App/running-coach-app/pull/273)) were on `main` before the sprint's documentation work; the sprint reports them instead of re-merging them.
- **`TOS-03` was closed on evidence the sprint did not wait for.** The Week 8 phone session already showed on-device answers with no network permission; [#301](https://github.com/Running-Coach-App/running-coach-app/pull/301) moved the threshold to `Achieved` when the review failed, rather than leaving the goal open until a meeting happened.

## What Did Not

| Problem | Root cause |
| --- | --- |
| **The sprint goal was not met with the `Customer`.** The plan said he would watch a coached session on the VM without taking the phone out; the review was cancelled twice in a row (Week 8 and Week 9), so `UAT-01` to `UAT-03` have no result. | The only path to his verdict was a live call while a teammate on campus ran the phone. Travel cancelled that path; nothing in the tracker owned an offline substitute — recorded run video, async pass/fail, or a written criterion-by-criterion reply — until the deviation was written at sprint close ([#301](https://github.com/Running-Coach-App/running-coach-app/pull/301)). |
| **`UT-01` ran without the protocol `QR-09` needs.** Three counted sessions landed on 2026-11-29 and 2026-11-30, after [`DEC-041`](../../docs/decisions.md#dec-041), but no observer's sheet was kept, so `QR-09` stays `Not verified`. | The sprint prioritised sessions before the missing review and before observed main-task outcomes; the customer still wants the written report in his `Customer` role. |
| **Release signing was validated on a tree CI does not fully exercise on pull requests.** Gradle 9.9.2 ([#284](https://github.com/Running-Coach-App/running-coach-app/pull/284)) had to be checked on a release build before `v0.6.2`, because Android CI on pull requests builds debug only. | The configuration plan already named that gap; this sprint paid it on the REL-09 cut rather than discovering it at tag time like `v0.6.0`. |
| **Handoff expectations beyond `DEC-041` were not recorded.** Script questions 12–14 never ran because the review did not take place. | Handoff preparation for Submission 9 records what he said on Telegram and what is missing; it does not invent answers the meeting would have produced. |

## Actions

| Action | Owner | Impact | Reason | Carried |
| --- | --- | --- | --- | --- |
| Require a pull request's branch to be up to date with `main` before merge | sirjaey | High | Carried from `SPRINT-08`; CHANGELOG conflicts on every late merge this month are the same failure in a different file | Yes |
| Check a pull request's base branch mechanically | sirjaey | High | Carried from `SPRINT-06` onward; still not enforced | Yes |
| Settle the last two vendor URLs the web archive will not take | ObeTech1 | Medium | Carried from `SPRINT-04`; two of 62 left | Yes |

## Carried Actions

The two actions in [`SPRINT-08`'s retrospective](../week-08/sprint-retrospective.md#actions) marked `Carried: Yes`.

| Action, as written in `SPRINT-08` | Owner | Outcome |
| --- | --- | --- |
| "Check a pull request's base branch mechanically, so a branch that targets anything but `main` cannot be merged by accident" | sirjaey | **Not done.** Re-listed in `## Actions` with `Carried: Yes`. |
| "Settle the last two vendor URLs the web archive will not take: cite a page that can be archived, or record in place that no snapshot exists and why" | ObeTech1 | **Not done.** The two URLs are unchanged. Re-listed in `## Actions` with `Carried: Yes`. |
