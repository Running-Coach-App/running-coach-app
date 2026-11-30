# UT-01 Results

Four sessions ran on 2026-11-29 and 2026-11-30. Three are counted: `P-01`, `P-03` and `P-04`. `P-02` is not counted, because the participant does not take a phone when they exercise and uses no app while doing so, which puts them outside [the participant profile](README.md#participant-profile); the code is retired.

**The observation sheets were not kept.** Each participant's questionnaire was collected: the pre-test, the SEQ after each task, the SUS and the open-ended post-test. But no observer's sheet was filed for any session. So the outcome of each task (`Unaided`, `Assisted` or `Failed`), its time, the hints given and the pocket-exit count were not recorded, and are reported below as not observed rather than reconstructed. [`QR-09 QRT-01`](../../quality-requirements/qr/QR-09.md#qrt-01) is read from the main task's `Unaided` outcomes, so it stays `Not verified`; [the testing plan](../../project-plan.md#quality-requirement-testing-plan) carries the verdict.

## The Results

| Participant | Main task | Main time | Main SEQ | Secondary 1 | Sec 1 time | Sec 1 SEQ | Secondary 2 | Sec 2 time | Sec 2 SEQ | SUS | Hints | Pocket exits |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [P-01](sessions/P-01.md) | Not observed | Not observed | 2 | Not observed | Not observed | 3 | Not observed | Not observed | 5 | 80 | Not observed | Not counted; none during the run, self-reported |
| [P-03](sessions/P-03.md) | Not observed | Not observed | 6 | Not observed | Not observed | 6 | Not observed | Not observed | 1 | 92.5 | Not observed | Not counted; at least one, self-reported |
| [P-04](sessions/P-04.md) | Not observed | Not observed | 6 | Not observed | Not observed | 7 | Not observed | Not observed | 1 | 90 | Not observed | Not counted; at least one, self-reported |

- **Main task completion:** not observed, so neither the count that reached the end state nor the count `Unaided` can be given.
- **Main task median time:** not observed.
- **Median SEQ** (1 very difficult, 7 very easy), `n=3`: main task 6; secondary task 1 (what the coach said) 6; secondary task 2 (a slower voice) 1.
- **SUS**, `n=3`: mean 87.5, median 90. Computed from the recorded answers with the formula in [`surveys.md`](surveys.md#the-score).
- **Pocket exits:** not counted by an observer. Each participant said in the post-test whether they took the phone out: `P-01` not during the run, only at the end to see the summary; `P-03` once, to switch the microphone off to talk to someone; `P-04` once, to check the clock for another appointment.
- **Instrumentation comparison:** not possible. No session's exported events were filed, and with no observer's sheet there is nothing to compare them against.
- **Retired code:** `P-02`, outside the participant profile. The answers are kept in the private repository and were read for context, but they are in no aggregate above.

## Findings

### Finding 1

A runner who wants the coach to speak more slowly cannot find where to change it.

- **Severity:** Major. Two of the three counted participants rated the task 1 of 7, the lowest possible, and the setting is one a runner reaches for mid-run.
- **Tasks:** secondary task 2, `UT-01 P-03, UT-01 P-04`; `UT-01 P-01` raised the same in the post-test.
- **Evidence:** SEQ 1 from [P-03](sessions/P-03.md) and [P-04](sessions/P-04.md); [P-01](sessions/P-01.md) asked for the speech-rate control on the run screen rather than in a sub-menu. The control is on **Profile**, under **Voice speed**.
- **Recommendation:** put the speaking speed on the **Run** screen.
- **Task issue:** [#303](https://github.com/Running-Coach-App/running-coach-app/issues/303)

### Finding 2

A runner who has just started a session cannot tell whether the coach has begun tracking.

- **Severity:** Minor. One counted participant, who rated the main task 2 of 7 and named this as the moment they did not know what was happening.
- **Tasks:** main task, `UT-01 P-01`.
- **Evidence:** [P-01](sessions/P-01.md)'s post-test answer to question 2. The coach says "Session started." at once, but distance and pace wait for a location fix, and nothing says when that arrives.
- **Recommendation:** say once when distance starts counting.
- **Task issue:** [#304](https://github.com/Running-Coach-App/running-coach-app/issues/304)

### Finding 3

A runner who needs to talk to someone mid-run has to take the phone out to stop the coach listening.

- **Severity:** Minor. One counted participant, and it did not stop the task.
- **Tasks:** main task, `UT-01 P-03`.
- **Evidence:** [P-03](sessions/P-03.md) took the phone out to switch the microphone off, and asked for a voice command for it.
- **Recommendation:** a spoken phrase that switches the microphone off, with a decided way back on.
- **Task issue:** [#305](https://github.com/Running-Coach-App/running-coach-app/issues/305)

### Finding 4

The first stats line arrives later than a runner expects.

- **Severity:** Minor. One counted participant.
- **Tasks:** main task, `UT-01 P-04`.
- **Evidence:** [P-04](sessions/P-04.md) found the three-minute wait for the first stats line longer than expected.
- **Recommendation:** none in the product. The interval is already the runner's to set ([`FR-012`](../../functional-requirements/fr/FR-012.md)), and three minutes is the default the `Customer` chose; whether it stays the default is an open question put to him.
- **Task issue:** None. The behaviour is configurable and the default is a recorded decision.

## The Triage Plan

Written before the sessions, so that what happens to a finding is not decided by how inconvenient it is.

1. **Every finding is triaged.** Each one gets its severity, a decision on whether it becomes a task issue, and the sprint the work is scheduled in. A finding the team decides not to act on is still recorded, with the reason.
2. **A significant finding becomes work.** If any finding is `Critical` or `Major`, at least one of them becomes a task issue scheduled in [`SPRINT-08`](../../project-plan.md#sprint-08). If the sessions find nothing significant, no issue is forced and the results say so.
3. **A behaviour change or a defect names what it serves.** Such a task issue links the user story and the `AC-nn` it belongs to and names the `FR-nnn` or the `ADR-nnn` in its `### Requirements` section. A defect names one and never says `None`. A task that is not product work says `None: repository upkeep`.
4. **The citation goes both ways.** The task issue cites the finding by its path and anchor, and the finding's `**Task issue:**` field links the issue.
5. **A fix that lands in `SPRINT-08` is in `REL-08`.** One that lands later moves to `SPRINT-09`, and the Week 8 report says so.
6. **The verdict is not recorded here.** [The testing plan](../../project-plan.md#quality-requirement-testing-plan) records `QR-09 QRT-01` as `Passes` or `Fails` with its `Checked` sprint and this file as its evidence. This file states what was found; the plan states what it settled.

**How it was applied.** The sessions ran in `SPRINT-09`, not `SPRINT-08`, so the plan's sprint numbers move by one. Finding 1 is `Major`, and its issue, [#303](https://github.com/Running-Coach-App/running-coach-app/issues/303), is scheduled in `SPRINT-09`, the run week's sprint. Findings 2 and 3 are `Minor` and their issues are in the unscheduled product backlog. Finding 4 has no issue, with the reason given.

## Limitations

- **Sample:** three counted participants, the minimum the test was designed for; five was the target. Every figure above is for `n=3` and supports no claim about runners in general.
- **Relation to the target user:** all three run more than once a week, always carry a phone in a pocket, and have used a running app (two had used one that speaks during the run). They are more practised than the beginner-to-intermediate runner [the product vision](../../product-vision.md) is for.
- **Build and environment:** not recorded on the sheets.
- **Not measured:** every observed measure, because no observation sheet was kept: task outcomes, times on task, hints, and pocket-exit counts. The instrumentation could not have covered the secondary tasks or the pocket question in any case, as [the record](README.md#what-the-instrumentation-cannot-cover) says.
- **Quotes:** none are published, because no session's quote consent is on file in the private repository.

## Conclusion

The three runners rated the product usable, with a mean SUS of 87.5 (`n=3`), and all three said they would use it on their next run. The pocket session itself was rated easy by two of them (SEQ 6) and hard by one, who could not tell when it had started counting. Making the coach speak more slowly was the one task that failed in the participants' own judgement: two of three rated it 1 of 7, and the setting's location is [Finding 1](#finding-1).

What the sessions cannot say is whether a runner completes the pocket session without help, which is [`QR-09`](../../quality-requirements/qr/QR-09.md)'s measure against its bar of 0.6. No observer recorded the main task's outcomes, so the measure has no value and [the testing plan](../../project-plan.md#quality-requirement-testing-plan) keeps `QR-09 QRT-01` `Not verified`.
