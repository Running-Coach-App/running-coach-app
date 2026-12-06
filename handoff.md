# Running Coach App handoff

The Sprint 10 review and handoff did not take place in person. On Telegram on **2026-12-04** the `Customer` declined a further meeting for the combined review and handoff. **Handoff acceptance is pending** until he answers a one-line acceptance question the team will send after this package is on `main`. See [the Sprint 10 meeting report](reports/week-10/meeting-report.md#summary) and [Week 9 handoff preparation](reports/week-09/README.md#handoff-preparation).

| Item | Status | Where it lives |
| --- | --- | --- |
| MVP and `REL-10` | Delivered | [Protected tag `v0.6.3` and release](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.6.3) ([`REL-10` in the project plan](docs/project-plan.md#rel-10)); product code frozen at this tag |
| Repository | Public during grading | [Product repository](https://github.com/Running-Coach-App/running-coach-app) |
| Deployment instructions | Delivered | [docs/deployment.md](docs/deployment.md) and [docs/setup.md](docs/setup.md) |
| Handoff UAT results | Not run | [`UAT-01` to `UAT-03`](docs/user-acceptance-tests.md#the-tests) were not run on `v0.6.3` because the review did not take place; each `SPRINT-10` index cell and [the Week 10 deviation](reports/week-10/README.md#deviations) record why |
| Deployed data | On-device only | Runs and optional usage records stay on the phone; a runner exports a file from **Profile** when they choose. No server holds runner data. The campus VM serves an installable APK only; see [docs/analytics.md](docs/analytics.md) |
| Product documentation | Delivered | [README.md](README.md), [docs/setup.md](docs/setup.md), and the [documentation site](https://running-coach-app.github.io/running-coach-app/) |
| Dashboards and access | None for production analytics | The release build sends nothing. Campus `main-debug` can upload usage events when configured; values are in the Week 10 Moodle wrapper **For customer** |
| Credentials | Provided privately | Week 10 Moodle wrapper **For customer** (VM SSH, if still needed before shutdown) |
| Limitations | Open | Pocket use failed on the `Customer`'s Pixel 8 ([#219](https://github.com/Running-Coach-App/running-coach-app/issues/219)); battery on long runs ([#222](https://github.com/Running-Coach-App/running-coach-app/issues/222)); GPS drift when still ([#251](https://github.com/Running-Coach-App/running-coach-app/issues/251)); no training plan; `US-01` and `US-04` not accepted without his review |
| Open issues | Open and unscheduled | [Repository Issues page](https://github.com/Running-Coach-App/running-coach-app/issues) |
| Private usability-data deletion | Deleted on 2026-12-06 | The private usability-data repository and its history, the recordings folder, the questionnaire responses and the team's local copies; recorded in [the `UT-01` record](docs/usability-tests/ut-01/README.md#consent-and-data) and dated in the Week 10 Moodle wrapper **For customer**. No repository privatisation was requested |
| Usability results | Published (sanitized) | [UT-01 results](docs/usability-tests/ut-01/results.md) and sanitized session notes under [docs/usability-tests/ut-01/sessions/](docs/usability-tests/ut-01/sessions/) |
