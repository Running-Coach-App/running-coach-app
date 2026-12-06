# Week 10 report

Team 4 · Running Coach App · Submission 10 scope.

## Summary

**The final release is [`REL-10`](../../docs/project-plan.md#rel-10), tagged [`v0.6.3`](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.6.3).** Nothing a runner sees changed since `v0.6.2`; the tag freezes product code and carries the Gradle 9.9.3 and Android Gradle plugin 9.5.3 updates.

- **Handoff:** [`handoff.md`](../../handoff.md) and [handoff results](#handoff-results). The Sprint 10 review and handoff **did not take place**; the `Customer` declined a further meeting on Telegram on **2026-12-04** ([`DEC-042`](../../docs/decisions.md#dec-042)). **Handoff acceptance is pending** a one-line Telegram question.
- **Acceptance tests:** [`UAT-01` to `UAT-03`](../../docs/user-acceptance-tests.md#the-tests) were **not run** on `v0.6.3` ([Deviations](#deviations)).
- **Threshold goals:** all course goals were already settled; [threshold review](#threshold-of-success-results).
- **Reflection:** [reports/week-10/reflection.md](reflection.md).

Links: [meeting report](meeting-report.md) · [meeting script](meeting-script.md) · [retrospective](sprint-retrospective.md) · [AI usage](ai-usage.md).

## Handoff results

| Item | Outcome |
| --- | --- |
| `REL-10` / `v0.6.3` | Released 2026-12-05; see [`handoff.md`](../../handoff.md) |
| In-person review and UAT runs | Not held; see [meeting report](meeting-report.md#user-acceptance-tests) |
| Customer handoff decision | **Pending** — see [meeting report](meeting-report.md#decisions) |
| Package rows | [`handoff.md`](../../handoff.md) |

## Threshold of success results

| Goal | Status | Evidence |
| --- | --- | --- |
| [TOS-01](../../docs/threshold-of-success.md#tos-01) | Met | Week 3 |
| [TOS-02](../../docs/threshold-of-success.md#tos-02) | Missed | Week 5 / Week 7 |
| [TOS-03](../../docs/threshold-of-success.md#tos-03) | Achieved | Week 8 phone session; Week 9 close |

No threshold goal was `Open` at the planned handoff; none was reviewed in a meeting because the handoff did not take place.

## Coverage

| Deliverable | Where |
| --- | --- |
| Sprint 10 plan and `REL-10` | [`docs/project-plan.md#sprint-10`](../../docs/project-plan.md#sprint-10) |
| Handoff package | [`handoff.md`](../../handoff.md) |
| UAT record | [`docs/user-acceptance-tests.md`](../../docs/user-acceptance-tests.md) |
| Meeting script and report | [meeting-script.md](meeting-script.md), [meeting-report.md](meeting-report.md) |
| Retrospective | [sprint-retrospective.md](sprint-retrospective.md) |
| Project reflection | [reflection.md](reflection.md) |
| AI usage | [ai-usage.md](ai-usage.md) |
| Root README for product users | [README.md](../../README.md) |

## Contribution

| Member | Work |
| --- | --- |
| Ezekiel-Gadzama | `handoff.md`, Sprint 10 meeting script and report ([#313](https://github.com/Running-Coach-App/running-coach-app/issues/313)), UAT and threshold updates ([#314](https://github.com/Running-Coach-App/running-coach-app/issues/314)), retrospective and velocity ([#319](https://github.com/Running-Coach-App/running-coach-app/issues/319)), [`DEC-042`](../../docs/decisions.md#dec-042) |

## Deviations

1. **The Sprint 10 review and handoff did not take place.** On Telegram on **2026-12-04** the `Customer` declined a further meeting. So no acceptance test ran with him on [`v0.6.3`](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.6.3): [`UAT-01` to `UAT-03`](../../docs/user-acceptance-tests.md#the-tests) have no `SPRINT-10` run row, [`REL-10`](../../docs/project-plan.md#rel-10) lists no checked UAT, and handoff acceptance is pending. [`DEC-042`](../../docs/decisions.md#dec-042) records the declined meeting, not acceptance or refusal of the package.

## Privacy

No private-only material was added in this week's report files. Sanitized usability notes carry participant codes only. Private values stay in the Moodle wrapper.
