# Project plan

Running Coach App, team 4.

## Milestones

### MLS-03

- Due: 2026-10-17
- Sprints: [SPRINT-03](#sprint-03)
- Advances: [TOS-01](threshold-of-success.md#tos-01)

A runner puts the phone in a pocket, starts a session, and hears what to do and how the run is going until they stop.
That slice is the Week 2 candidate: [US-01](https://github.com/Running-Coach-App/running-coach-app/issues/37), [US-02](https://github.com/Running-Coach-App/running-coach-app/issues/38), [US-03](https://github.com/Running-Coach-App/running-coach-app/issues/39), and [US-04](https://github.com/Running-Coach-App/running-coach-app/issues/40).

### MLS-05

- Due: 2026-10-31
- Sprints: [SPRINT-05](#sprint-05)
- Advances: [TOS-02](threshold-of-success.md#tos-02)

Somebody outside the team gets the product onto a phone and finishes one pocket session, without a member of the team present.

The slice stops being a thing we demonstrate and becomes a thing another person can obtain, install, and use. The build is published rather than passed around, the steps to get it are written down, and the checks that say it works run without anyone asking them to.

### MLS-07

- Due: 2026-11-14
- Sprints: [SPRINT-06](#sprint-06), [SPRINT-07](#sprint-07)
- Advances: [TOS-02](threshold-of-success.md#tos-02), [TOS-03](threshold-of-success.md#tos-03)

A runner who is not on the team uses the coach on a real run, and the team can say afterwards what that runner heard.

This increment is about evidence rather than features. It needs the product to report enough about a session for the team to tell what happened, and a written way of asking a runner to use it and recording what they say, so the next decisions rest on a stranger's run rather than on ours.

## Sprints

### SPRINT-03

A clean checkout of main speaks a start, the run's time, pace, and distance, an effort cue when the effort changes, and an answer to one spoken stat question, then a stop.

- Due: 2026-10-17

#### REL-03

- **Tag:** [`v0.1.0`](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.1.0)
- **Date:** 2026-10-18
- **Ships:** the Week 3 pocket-session slice on `main` (start/stop, spoken time/pace/distance, effort cue, spoken stat answer), plus the Week 3 docs and validation record.

### SPRINT-04

The same slice has a repeatable build, tests, and an architecture the next increment can extend.

- Due: 2026-10-24
- Sprint Backlog: [the issues scheduled into SPRINT-04](https://github.com/Running-Coach-App/running-coach-app/milestone/2)
- Planned Velocity: 0 points. No story was scheduled into this sprint; all nineteen issues in its milestone were tasks, so there were no `Story Points` to plan with.
- Actual Velocity: 0 points. Nothing moved out of the sprint: every issue scheduled into it closed. The stories the work served stayed unscheduled, so no story points were earned, and they remain in the product backlog for `SPRINT-05` to select.

#### REL-04

- **Tag:** [`v0.2.0`](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.2.0)
- **Date:** 2026-10-25
- **Ships:** the spoken coach brought in line with `DEC-011`, `DEC-012`, and `DEC-013`, the quality and functional requirements, the container view and the architectural decision records, the glossary and the team's `AGENTS.md`, and a workflow that builds and tests the product code.

### SPRINT-05

Somebody outside the team can obtain the product, install it, and finish a pocket session, and the checks that say it works run without being asked.

- Due: 2026-10-31
- Sprint Backlog: [the issues scheduled into SPRINT-05](https://github.com/Running-Coach-App/running-coach-app/milestone/3)
- Planned Velocity: 22 points, from the `Story Points` of the five stories scheduled into this sprint: [US-01](https://github.com/Running-Coach-App/running-coach-app/issues/37) 5, [US-03](https://github.com/Running-Coach-App/running-coach-app/issues/39) 3, [US-04](https://github.com/Running-Coach-App/running-coach-app/issues/40) 8, [US-05](https://github.com/Running-Coach-App/running-coach-app/issues/41) 3, and [US-10](https://github.com/Running-Coach-App/running-coach-app/issues/141) 3.
- Actual Velocity: 3 points, from [US-05](https://github.com/Running-Coach-App/running-coach-app/issues/41) alone. [US-01](https://github.com/Running-Coach-App/running-coach-app/issues/37), [US-03](https://github.com/Running-Coach-App/running-coach-app/issues/39), [US-04](https://github.com/Running-Coach-App/running-coach-app/issues/40), and [US-10](https://github.com/Running-Coach-App/running-coach-app/issues/141) moved to [SPRINT-06](#sprint-06), 19 points in all, because the `Customer` has not installed the product and could not accept them against their criteria. `US-05` was closed on the team's judgement rather than on his acceptance, which [the definition of done](definition-of-done.md) requires.

#### REL-05

- **Released:** [v0.3.0](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.3.0) on 2026-10-31.
- **Checked QRs:**
  - [QR-01](quality-requirements/qr/QR-01.md)
  - [QR-02](quality-requirements/qr/QR-02.md)

Each test's result, and the sprint of its last check, is in the [Quality Requirement Testing Plan](#quality-requirement-testing-plan).

### SPRINT-06

The product records what it did during a session, so the team can tell how the coach was used and why a run went wrong, without asking the runner.

- Due: 2026-11-08
- Sprint Backlog: [the issues scheduled into SPRINT-06](https://github.com/Running-Coach-App/running-coach-app/milestone/4)
- Planned Velocity: 27 points, from the `Story Points` of the six stories scheduled into this sprint: [US-01](https://github.com/Running-Coach-App/running-coach-app/issues/37) 5, [US-03](https://github.com/Running-Coach-App/running-coach-app/issues/39) 3, [US-04](https://github.com/Running-Coach-App/running-coach-app/issues/40) 8, [US-10](https://github.com/Running-Coach-App/running-coach-app/issues/141) 3, [US-12](https://github.com/Running-Coach-App/running-coach-app/issues/167) 5, and [US-13](https://github.com/Running-Coach-App/running-coach-app/issues/168) 3. Four of them carried from `SPRINT-05` unaccepted.
- Actual Velocity: 0 points. No story was completed, because [the definition of done](definition-of-done.md#story) closes a story only on the `Customer`'s acceptance and nothing was presented at the Week 6 meeting. All six scheduled stories move to `SPRINT-07`, 27 points in all. [US-12](https://github.com/Running-Coach-App/running-coach-app/issues/167) is the one that was built: its acceptance criteria pass on `main` and both its task issues closed, but its user is a product analyst on this team rather than the `Customer`, so the rule as written leaves it open. [US-13](https://github.com/Running-Coach-App/running-coach-app/issues/168) was specified and not built, and its instrumentation is [issue #175](https://github.com/Running-Coach-App/running-coach-app/issues/175).

#### REL-06

- **Released:** [v0.4.0](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.4.0) on 2026-11-08.
- **Checked QRs:**
  - [QR-05](quality-requirements/qr/QR-05.md)

Each test's result, and the sprint of its last check, is in the [Quality Requirement Testing Plan](#quality-requirement-testing-plan).

### SPRINT-07

A runner who has never seen the product can be handed it and asked to use it, and the team can tell from a written test, rather than from being in the room, where the product loses them.

- Due: 2026-11-15
- Sprint Backlog: [the issues scheduled into SPRINT-07](https://github.com/Running-Coach-App/running-coach-app/milestone/5)
- Planned Velocity: 27 points, from the `Story Points` of the six stories carried into this sprint unaccepted at the close of `SPRINT-06`: [US-01](https://github.com/Running-Coach-App/running-coach-app/issues/37) 5, [US-03](https://github.com/Running-Coach-App/running-coach-app/issues/39) 3, [US-04](https://github.com/Running-Coach-App/running-coach-app/issues/40) 8, [US-10](https://github.com/Running-Coach-App/running-coach-app/issues/141) 3, [US-12](https://github.com/Running-Coach-App/running-coach-app/issues/167) 5, and [US-13](https://github.com/Running-Coach-App/running-coach-app/issues/168) 3. The week's own work — the `UT-01` design, its instrumentation, the quality requirement, and the release — is tasks, which carry no points. [`SPRINT-06`'s retrospective](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-06/sprint-retrospective.md#actions) carries an action to plan only the points the team can finish on its own, and four of these six stories are still blocked on an install the team cannot perform; they are recorded here as scheduled because they are in the milestone, and what the sprint actually finished is in `Actual Velocity` below.
- Actual Velocity: 3 points, the project's first. [US-03](https://github.com/Running-Coach-App/running-coach-app/issues/39) is accepted: the `Customer` ran with the product and heard the effort cues without looking at it — "it would tell me to run harder, or slow down. I thought it was okay" — which is its `AC-01`, and the team records the story as closed on that. Its `AC-02`, that a session with no change of effort says nothing, was not exercised on his run; the acceptance rests on what he used and said rather than on both criteria being observed, and this line says so rather than implying otherwise. The other five did not close. [US-01](https://github.com/Running-Coach-App/running-coach-app/issues/37) failed outright: the pocket session answered nothing and he took the phone out. [US-04](https://github.com/Running-Coach-App/running-coach-app/issues/40) failed on pace and on the breadth of questions. [US-10](https://github.com/Running-Coach-App/running-coach-app/issues/141) was not tried. [US-12](https://github.com/Running-Coach-App/running-coach-app/issues/167) and [US-13](https://github.com/Running-Coach-App/running-coach-app/issues/168) are internal and unchanged. Those five move to `SPRINT-08`, 24 points in all, alongside the seven issues the meeting’s decisions opened.

#### REL-07

- **Released:** [v0.5.0](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.5.0) on 2026-11-14.
- **Checked QRs:**
  - [QR-06](quality-requirements/qr/QR-06.md)
  - [QR-08](quality-requirements/qr/QR-08.md)

Each test's result, and the sprint of its last check, is in the [Quality Requirement Testing Plan](#quality-requirement-testing-plan).

### SPRINT-08

The `Customer` can finish a pocket session on the Pixel 8 after the Week 7 failures are addressed, and the team has run and reported the planned usability sessions against a build that reflects his feedback.

- Due: 2026-11-21
- Sprint Backlog: [the issues scheduled into SPRINT-08](https://github.com/Running-Coach-App/running-coach-app/milestone/6)
- Planned Velocity: 11 points, from the `Story Points` of the three stories scheduled into this sprint: [US-10](https://github.com/Running-Coach-App/running-coach-app/issues/141) 3, [US-12](https://github.com/Running-Coach-App/running-coach-app/issues/167) 5, and [US-13](https://github.com/Running-Coach-App/running-coach-app/issues/168) 3. All three carried from `SPRINT-07` unaccepted. The week's own work — the usability results, the configuration plan and its evaluation, the glossary and risk updates, the report, and `REL-08` — is tasks, which carry no points.
  - **[US-01](https://github.com/Running-Coach-App/running-coach-app/issues/37) and [US-04](https://github.com/Running-Coach-App/running-coach-app/issues/40) were unscheduled at planning rather than counted**, which is what [`SPRINT-07`'s retrospective](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-07/sprint-retrospective.md#actions) asked for after the action had been carried through three sprints. Neither is work the team can finish on its own: both can only be accepted on the `Customer`'s retest of the build carrying the Week 7 changes, which is [his action point](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-07/meeting-report.md#action-points) due 2026-11-21. They stay in the product backlog, unscheduled, and return to a sprint once the retest has happened. Counting them would have made this 24 — the shape of the figure the three previous sprints reported and never met. What the sprint actually finished is in `Actual Velocity` below.
- Backlog order after the Week 7 review: first investigate and fix or document the Pixel 8 pocket-session failure ([#219](https://github.com/Running-Coach-App/running-coach-app/issues/219)) and establish headset microphone routing ([#220](https://github.com/Running-Coach-App/running-coach-app/issues/220)), because these block the product's central pocket-use promise. Next address the spoken-question gaps ([#221](https://github.com/Running-Coach-App/running-coach-app/issues/221)), battery use ([#222](https://github.com/Running-Coach-App/running-coach-app/issues/222)), the stats interval ([#223](https://github.com/Running-Coach-App/running-coach-app/issues/223)), lock-screen controls ([#224](https://github.com/Running-Coach-App/running-coach-app/issues/224)), and the README onboarding gap ([#225](https://github.com/Running-Coach-App/running-coach-app/issues/225)). Run the `UT-01` sessions in parallel only when the private data setup and instrumentation verification are ready; retain its consent and observation protocol.
- The `Customer`'s retest of the updated interface and a JSON run report is due this sprint. The retest must check the changes that landed after his first run, while the Pixel 8 and headset issues stay explicit acceptance risks until verified.
- This refinement follows the evidence and decisions in the [Week 7 meeting report](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-07/meeting-report.md#summary), especially the failed pocket session and [DEC-034](decisions.md#dec-034) through [DEC-039](decisions.md#dec-039). It does not treat the suspected microphone cause as confirmed.

The usability work remains in the backlog: counted [`UT-01`](usability-tests/ut-01/README.md) sessions, sanitized notes, results, findings and triage, the [`QR-09`](quality-requirements/qr/QR-09.md) verdict, and `REL-08`. The `SPRINT-08` planning review can reorder these items against the fixes, but must not count sessions until the private data setup and instrumentation verification are complete.

#### REL-08

- **Released:** [v0.6.1](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.6.1) on 2026-11-21, the first release published as a signed release build. [v0.6.0](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.6.0) was tagged first and carries no APK: its release build could not resolve its dependencies, and the tag cannot be moved.
- **Checked QRs:** none. [QR-07](quality-requirements/qr/QR-07.md) and [QR-09](quality-requirements/qr/QR-09.md) were planned for this sprint and neither test ran; both move to `SPRINT-09`.

Each test's result, and the sprint of its last check, is in the [Quality Requirement Testing Plan](#quality-requirement-testing-plan).

### SPRINT-09

The `Customer` sees a runner start, question, and stop a coached session without taking the phone out, on the build deployed to the university VM, and the team knows what he needs to receive at the handoff.

- **Due:** 2026-11-29
- **Sprint Backlog:** [the issues scheduled into SPRINT-09](https://github.com/Running-Coach-App/running-coach-app/milestone/7)
- **Planned Velocity:** 13, from the `Story Points` of the two stories scheduled into this sprint: [US-01](https://github.com/Running-Coach-App/running-coach-app/issues/37) 5 and [US-04](https://github.com/Running-Coach-App/running-coach-app/issues/40) 8. They are the stories the three acceptance tests exercise: `UAT-01` and `UAT-03` check `US-01`'s hands-off session, and `UAT-02` checks `US-04`'s spoken answer.
- Backlog order: the acceptance tests and the review first ([#286](https://github.com/Running-Coach-App/running-coach-app/issues/286), [#287](https://github.com/Running-Coach-App/running-coach-app/issues/287), [#288](https://github.com/Running-Coach-App/running-coach-app/issues/288)), because everything the sprint reports depends on them; then the `UT-01` sessions with participants other than the `Customer` ([#255](https://github.com/Running-Coach-App/running-coach-app/issues/255)), which he asked for on Telegram on 2026-11-28 instead of taking part himself ([`DEC-041`](decisions.md#dec-041)); then the release and the report. The `SPRINT-08` carry-overs stay in the sprint, with [#251](https://github.com/Running-Coach-App/running-coach-app/issues/251)'s stationary-distance criterion and [#219](https://github.com/Running-Coach-App/running-coach-app/issues/219)'s Pixel 8 pocket failure as the two that bear on `UAT-01`.
- **Actual Velocity:** 0. Neither story was accepted: the Sprint 9 review did not take place, so no acceptance test ran against either. The sprint's task work — UAT definitions, the Week 9 report, [`DEC-041`](decisions.md#dec-041), counted `UT-01` sessions without observer outcomes, the missing-review deviation, and `REL-09` — closed on `main`. Both stories and every other unfinished `SPRINT-09` issue return to the unscheduled product backlog, open and with their priorities.

#### REL-09

- **Released:** [v0.6.2](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.6.2) on 2026-11-30. Nothing a runner sees changed since `v0.6.1`; the release carries the Gradle 9.9.2 update and the sprint's documentation.
- **Checked QRs:** None. The `UT-01` sessions behind [`QR-09`](quality-requirements/qr/QR-09.md) ran, but no main-task outcome was observed, so it has no result; [`QR-07`](quality-requirements/qr/QR-07.md) did not run.
- **Checked UATs:** None. The Sprint 9 review did not take place, so [`UAT-01` to `UAT-03`](user-acceptance-tests.md#the-tests) were not run; the [Week 9 report](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-09/README.md#deviations) records why.

Each test's result, and the sprint of its last check, is in the [Quality Requirement Testing Plan](#quality-requirement-testing-plan).

### SPRINT-10

The `Customer` receives the final release, `REL-10`, as a signed build with a handoff package that tells him how to install, build and deploy it, what the acceptance tests found, and what it still cannot do.

- **Due:** 2026-12-06
- **Sprint Backlog:** [the issues scheduled into SPRINT-10](https://github.com/Running-Coach-App/running-coach-app/milestone/8)
- **Planned Velocity:** 0. No user story is scheduled: the sprint prepares the handoff and finishes the release, the final report and the reflection, as the course recommends for the last sprint. `US-01` and `US-04` stay in the product backlog, because only a review with the `Customer` could accept them.
- Backlog order: the README rewrite and the Week 10 report placeholder ([#317](https://github.com/Running-Coach-App/running-coach-app/issues/317), [#315](https://github.com/Running-Coach-App/running-coach-app/issues/315)), so the new README's link resolves; then `REL-10` ([#312](https://github.com/Running-Coach-App/running-coach-app/issues/312)), because the handoff and the acceptance tests need the tagged build; then `handoff.md` and the review ([#313](https://github.com/Running-Coach-App/running-coach-app/issues/313)) with the acceptance tests ([#314](https://github.com/Running-Coach-App/running-coach-app/issues/314)); then the retrospective, the AI usage report and the reflection ([#319](https://github.com/Running-Coach-App/running-coach-app/issues/319), [#320](https://github.com/Running-Coach-App/running-coach-app/issues/320), [#316](https://github.com/Running-Coach-App/running-coach-app/issues/316)); and the final repository state last ([#318](https://github.com/Running-Coach-App/running-coach-app/issues/318)).
- **Actual Velocity:** 0. No user story was scheduled or accepted. The sprint's task work — README rewrite, `REL-10`, [handoff.md](https://github.com/Running-Coach-App/running-coach-app/blob/main/handoff.md), the missing-handoff record, `UT-01` publication, reflection, and AI usage — closed on `main` where merged. There is no later sprint; unfinished stories and tasks remain in the unscheduled product backlog.

#### REL-10

- **Released:** [v0.6.3](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.6.3) on 2026-12-05, the final release and the minimum viable product. Nothing a runner sees changed since `v0.6.2`; it carries the Gradle 9.9.3 and Android Gradle plugin 9.5.3 updates. Product code is frozen at this tag.
- **Checked QRs:** None. No quality requirement test ran in `SPRINT-10`.
- **Checked UATs:** None. The Sprint 10 review and handoff did not take place, because the `Customer` declined a further meeting on Telegram on 2026-12-04, so [`UAT-01` to `UAT-03`](user-acceptance-tests.md#the-tests) were not run on this release; the [Week 10 report](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-10/README.md#deviations) records why.

## Progress Monitoring

- Review: the team's weekly review, Thursdays at 18:00 WAT, before the soft deadline. It reads [the threshold of success](threshold-of-success.md) and tracks [risk register issue #49](https://github.com/Running-Coach-App/running-coach-app/issues/49).
- Checked by: the accountable member of each scheduled issue reports its state, and the team walks that sprint's GitHub milestone against the sprint's goal.
- Visible at: the public GitHub project's table view, grouped by milestone, and the seven SPRINT-nn GitHub milestones. Both are created with the plan; this line gains their links once GitHub has assigned the numbers.

## Quality Requirement Testing Plan

One row per quality requirement test, in the order of [the quality requirements index](quality-requirements/README.md), with a test's number breaking a tie inside one requirement. Each row carries the test's result at its last check; the test's own section carries its definition.

| QR | QRT | Status | Checked | Planned for sprint | Evidence |
| --- | --- | --- | --- | --- | --- |
| [QR-01](quality-requirements/qr/QR-01.md) | [QR-01 QRT-01](quality-requirements/qr/QR-01.md#qrt-01) | Passes | SPRINT-05 | [SPRINT-05](#sprint-05) | [Android build #32 on `main`](https://github.com/Running-Coach-App/running-coach-app/actions/runs/41182999822): test step passed; local run had 18 passed, 0 skipped, and the cadence test took 0.002 s. |
| [QR-02](quality-requirements/qr/QR-02.md) | [QR-02 QRT-01](quality-requirements/qr/QR-02.md#qrt-01) | Passes | SPRINT-05 | [SPRINT-05](#sprint-05) | [Android build #32 on `main`](https://github.com/Running-Coach-App/running-coach-app/actions/runs/41182999822): unit tests and debug assembly passed. A temporary change to `SessionEngine.start` made `startAndStopAreSpokenAndTheSessionGoesQuiet` fail; restored source and reran all 18 tests successfully. |
| [QR-05](quality-requirements/qr/QR-05.md) | [QR-05 QRT-01](quality-requirements/qr/QR-05.md#qrt-01) | Passes | SPRINT-06 | [SPRINT-06](#sprint-06) | [reports/week-06/qr-05-qrt-01.md](https://github.com/Running-Coach-App/running-coach-app/blob/0cdccb28338deeb5d55a10c4a167d4d44076e9d2/reports/week-06/qr-05-qrt-01.md): scripted test reads a failed line from the file telemetry sink by its line ID and verifies the diagnostic fields. |
| [QR-06](quality-requirements/qr/QR-06.md) | [QR-06 QRT-01](quality-requirements/qr/QR-06.md#qrt-01) | Passes | SPRINT-07 | [SPRINT-07](#sprint-07) | `StabilitySoakTest`, 5 tests, 0 failures, run in the full suite of 35: an hour-long session at the real one-second cadence with the fix dropping for 90 s in every 10 min, ticks that go backwards and jump, 500 answers, and 50 start-and-stop cycles. The timed session took 10 ms against a 2,000 ms budget. |
| [QR-09](quality-requirements/qr/QR-09.md) | [QR-09 QRT-01](quality-requirements/qr/QR-09.md#qrt-01) | Not verified | None | [SPRINT-10](#sprint-10) | [`UT-01` results](usability-tests/ut-01/results.md). Three sessions were counted in `SPRINT-09`, but no observer's sheet was kept, so no main-task outcome was recorded and the proportion `Unaided` has no value. The `Customer` is not a respondent ([`DEC-041`](decisions.md#dec-041) on 2026-11-28). |
| [QR-08](quality-requirements/qr/QR-08.md) | [QR-08 QRT-01](quality-requirements/qr/QR-08.md#qrt-01) | Passes | SPRINT-07 | [SPRINT-07](#sprint-07) | `./scripts/scan.sh` exits 0: 149 locked dependencies checked against OSV.dev with none shipping an advisory, no network permission in the main manifest, no built release APK present for it to check ([#248](https://github.com/Running-Coach-App/running-coach-app/issues/248)), no networking type under `app/src/main`, and no credential in a tracked file. Adding `android.permission.INTERNET` to the main manifest makes it exit 1, which the `Security scan` workflow asserts on every run. The campus upload [`DEC-031`](decisions.md#dec-031) permits lives in the debug source set, which the scan deliberately does not cover. |
| [QR-07](quality-requirements/qr/QR-07.md) | [QR-07 QRT-01](quality-requirements/qr/QR-07.md#qrt-01) | Not verified | None | [SPRINT-10](#sprint-10) | Defined and not run, and moved from `SPRINT-07` to `SPRINT-08`. It reads `adb shell dumpsys location` before, during, and after a session on a physical phone. The reason for the move is that `SPRINT-07` put the team's one Android phone on the [`UT-01`](usability-tests/ut-01/README.md) design instead, and the `SPRINT-08` sessions bring a phone and a route together anyway, so the run is cheapest there. `reports/week-07/README.md` declares the move in its `## Deviations`. Not run in `SPRINT-09` either; moved to `SPRINT-10`. |
