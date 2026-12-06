# SPRINT-10 retrospective

Held 2026-12-06, closing the sprint that ran through the Assignment 10 deadline on **2026-12-06**.

## What Went Well

- **`REL-10` shipped as the honest final tag.** [`v0.6.3`](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.6.3) states that nothing a runner sees changed since `v0.6.2` and freezes product code ([#312](https://github.com/Running-Coach-App/running-coach-app/issues/312)).
- **The README speaks to installers, not graders.** Root [README.md](../../README.md) names what works, what does not, and where to download the signed APK ([#317](https://github.com/Running-Coach-App/running-coach-app/issues/317)).
- **`UT-01` evidence is public and sanitized.** Three counted sessions and [results.md](../../docs/usability-tests/ut-01/results.md) give the `Customer` the report he asked for per [`DEC-041`](../../docs/decisions.md#dec-041).
- **Handoff package exists without inventing a meeting.** [`handoff.md`](../../handoff.md) and the Sprint 10 meeting record say plainly that the review did not take place and that acceptance is pending ([#313](https://github.com/Running-Coach-App/running-coach-app/issues/313)).

## What Did Not

| Problem | Root cause |
| --- | --- |
| **No customer acceptance on `REL-10`.** `UAT-01` to `UAT-03` did not run; `US-01` and `US-04` stay unaccepted. | The `Customer` declined the Sprint 10 meeting on Telegram on **2026-12-04** ([`DEC-042`](../../docs/decisions.md#dec-042)), the second semester without a live review with him. |
| **`QR-09` and `QR-07` still have no run outcome.** | No observer sheet in `SPRINT-09`; no hardware QR run in `SPRINT-10`. |
| **Handoff acceptance is still open.** | Without the closed script question, the team must ask acceptance asynchronously. |

## Actions

| Action | Owner | Impact | Reason | Carried |
| --- | --- | --- | --- | --- |
| Delete private usability recordings and confirm in the Moodle wrapper before Submission 10 | sirjaey | High | Course requirement | No |
| Close the `SPRINT-10` milestone after the last open task merges | sirjaey | Medium | Sprint close | No |

## Carried Actions

The three actions from [`SPRINT-09`'s retrospective](../week-09/sprint-retrospective.md#actions) marked `Carried: Yes`. Per the final-sprint rule they are **not** re-listed in `## Actions` above.

| Action, as written in `SPRINT-09` | Owner | Outcome |
| --- | --- | --- |
| Require a pull request's branch to be up to date with `main` before merge | sirjaey | **Not done.** |
| Check a pull request's base branch mechanically | sirjaey | **Not done.** |
| Settle the last two vendor URLs the web archive will not take | ObeTech1 | **Not done.** |
