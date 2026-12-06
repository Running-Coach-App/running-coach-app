# Project reflection

## Lessons learned

The project showed us that customer availability, observed evidence and clear ownership shape what a sprint can honestly claim. The lessons below turn those experiences into practices we can use on another project.

## Lesson 1

**What happened:** The Sprint 9 review did not take place after the customer cancelled, and no acceptance tests ran. The final Sprint 10 handoff also did not take place, leaving the release without customer acceptance. The [Week 9 meeting report](../week-09/meeting-report.md) records the first missed review and the [REL-10 record](../../docs/project-plan.md#rel-10) records the missing handoff.

**Lesson:** When a sprint's acceptance depends on one person's availability, a scheduled meeting alone is not a reliable plan. Without a fallback, the team can finish release and preparation work but cannot validate the product or claim acceptance.

**Next time:** At sprint planning, agree on an alternate review date and an acceptable async review path with the customer. Make the fallback part of the acceptance plan and reserve time to act on the response before the deadline.

## Lesson 2

**What happened:** Three `UT-01` sessions were counted, but no observer's sheet was kept. The sessions produced survey results and useful findings, but no observed task outcomes, so [`QR-09 QRT-01`](../../docs/quality-requirements/qr/QR-09.md#qrt-01) remains `Not verified`. The [Week 9 usability summary](../week-09/README.md#usability-test) records the gap.

**Lesson:** Running a session does not prove the measure a quality requirement needs. The observation instrument and its owner must be ready before recruitment turns into a session.

**Next time:** Before the first session, rehearse the full protocol with the observer, confirm the task-outcome sheet is saved for each participant, and check the evidence against the analysis plan at the end of every session.

## Lesson 3

**What happened:** During Sprint 8, an issue inferred what happened in the room from product telemetry, although the log could not show whether a person had spoken. The issue was withdrawn and later reopened using direct measurement. The [Sprint 8 retrospective](../week-08/sprint-retrospective.md#what-did-not) records the mistake and its correction.

**Lesson:** Product logs describe product events; they do not establish what a person did or intended. A plausible explanation should remain an inference until someone who observed the event or a suitable instrument supports it.

**Next time:** For incidents involving people or the testing environment, label observations and hypotheses separately, then ask the person present before filing a cause as fact. Use instrumentation to test the hypothesis rather than to fill in missing context.

## Lesson 4

**What happened:** Sprint 8 had three pull request decisions made on checks tied to stale branches. One failed after the branch was updated, while another only went green after its base was refreshed. The [Sprint 8 retrospective](../week-08/sprint-retrospective.md#what-did-not) traces the delays to missing branch freshness requirements.

**Lesson:** A passing check is useful only when it ran against the code that will merge. Relying on people to infer freshness from timestamps makes an avoidable coordination failure likely.

**Next time:** Require branches to be up to date with the target branch before merge, and let CI rerun the checks on that tree. Keep merge decisions tied to the check results for the exact candidate commit.
