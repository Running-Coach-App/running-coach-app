# Sprint 10 review and handoff script

Combined Sprint Review and handoff for `SPRINT-10`. [The course script shape](https://github.com/inno-itpd/itpd/blob/main/requirements/customer-meetings-requirements.md#meeting-script) calls for 60 minutes in person.

## Context

- A runner with only a phone needs time, pace and distance without taking the phone out; the app speaks on a cadence and answers aloud.
- **Participants:** `Customer`, Ezekiel-Gadzama, sirjaey, ObeTech1.
- **Format:** In person on campus.
- **Goal:** Check [`REL-10`](../../docs/project-plan.md#rel-10) on the university production install, run [`UAT-01` to `UAT-03`](../../docs/user-acceptance-tests.md#the-tests), review open threshold goals, walk through [`handoff.md`](../../handoff.md), and obtain the `Customer`'s handoff decision.
- **Materials:** Build [`v0.6.3`](https://github.com/Running-Coach-App/running-coach-app/releases/tag/v0.6.3), [handoff package](../../handoff.md), [UAT record](../../docs/user-acceptance-tests.md), [threshold goals](../../docs/threshold-of-success.md), and [`UT-01` results](../../docs/usability-tests/ut-01/results.md) for [`DEC-041`](../../docs/decisions.md#dec-041).

## Agenda

1. 5 minutes — Permission questions and confirm the deployed tag on the production download page.
2. 25 minutes — `Customer` runs [`UAT-01`](../../docs/user-acceptance-tests.md#uat-01), [`UAT-02`](../../docs/user-acceptance-tests.md#uat-02), and [`UAT-03`](../../docs/user-acceptance-tests.md#uat-03) on an Android phone from production.
3. 20 minutes — Quality plan results, any still-open threshold goals, then walk through each row of [`handoff.md`](../../handoff.md).
4. 10 minutes — Read back the handoff acceptance decision, action points, and the open-issues link.

## Questions

1. Open — Starting from a clean install from production, what happens in [`UAT-01`](../../docs/user-acceptance-tests.md#uat-01), [`UAT-02`](../../docs/user-acceptance-tests.md#uat-02), and [`UAT-03`](../../docs/user-acceptance-tests.md#uat-03)?
2. Closed — Can you accept the handoff at `v0.6.3` with the recorded UAT outcomes and the limitations in [`handoff.md`](../../handoff.md)?
3. Open — What do you expect to receive after the course (deliverables, access, refusal criteria)?

## Roles

- Ezekiel-Gadzama moderates; sirjaey records decisions and outcomes; ObeTech1 observes and supports on campus if the `Customer` cannot reach production.
- `Customer` runs the tests on a phone. If access fails, a teammate runs the remaining journeys live for him to judge.

## Key improvements

Rewrite "Does the app work?" as "With the phone locked in your pocket for four minutes, do you hear time, pace and distance without taking it out?" so the outcome is observable on [`UAT-01`](../../docs/user-acceptance-tests.md#uat-01).
