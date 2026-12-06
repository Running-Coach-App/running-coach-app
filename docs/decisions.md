# Decisions

## DEC-001

Target the beginner to intermediate runner in the first release.

- **Status:** Active
- **Date:** 2026-10-02
- **Made by:** Customer
- **Source:** [the kickoff meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-01/meeting-report.md#decisions)
- **Why:** the `Customer` does not know what marathon runners' training requires, so the first release serves the runners he can speak for.

## DEC-002

Treat the phone alone as the baseline input, with a wearable optional.

- **Status:** Active
- **Date:** 2026-10-02
- **Made by:** Customer
- **Source:** [the kickoff meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-01/meeting-report.md#decisions)
- **Why:** he wants the product to run from whatever the phone already gives — motion sensors, microphone, GPS — and called a watch worth exploring rather than required.

## DEC-003

Do not ask for uploads of health or medical documents.

- **Status:** Active
- **Date:** 2026-10-02
- **Made by:** Customer
- **Source:** [the kickoff meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-01/meeting-report.md#decisions)
- **Why:** users will not upload them — they are either too lazy or treat it as a security problem — and the goal is to help people exercise, not to collect data.

## DEC-004

Keep processing on the phone where possible.

- **Status:** Active
- **Date:** 2026-10-02
- **Made by:** Customer
- **Source:** [the kickoff meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-01/meeting-report.md#decisions)
- **Why:** he would rather the run were processed on the phone than sent to the cloud, and expects a small model embedded on the device rather than a server.

## DEC-005

Leave social and friend-sharing features out of these ten weeks.

- **Status:** Active
- **Date:** 2026-10-02
- **Made by:** Customer
- **Source:** [the kickoff meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-01/meeting-report.md#decisions)
- **Why:** sharing between accounts means connections, security, and sharing and unsharing data, which he judged a project on its own and unreachable in ten weeks; he left it open as a later paid tier.

## DEC-006

Ship the first release on Android, in English.

- **Status:** Active
- **Date:** 2026-10-02
- **Made by:** Customer
- **Source:** [the kickoff meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-01/meeting-report.md#decisions)
- **Why:** he has no iOS device and cannot test one, and English is the language the team and he are both comfortable in.

## DEC-007

Drop GAP-01 and GAP-03.

- **Status:** Active
- **Date:** 2026-10-09
- **Made by:** Customer
- **Source:** [the Week 2 validation exchange](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-02/meeting-report.md#decisions)
- **Why:** he judged both gaps not important, and with no adaptive plan wanted there is nothing to explain and no load measure to connect.

## DEC-008

Scope the first release to reading stats aloud and answering simple verbal stats queries, with Gemma as the candidate engine.

- **Status:** Active
- **Date:** 2026-10-09
- **Made by:** Customer
- **Source:** [the Week 2 validation exchange](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-02/meeting-report.md#decisions)
- **Why:** for the scope of the project it is enough to read available stats to the user and to respond to simple verbal queries, with no fixed command list, and he suggested Google's open source small model Gemma to handle those queries and generate the responses.

## DEC-009

Build the minimum usable product as a Kotlin Android app, and speak with the platform voice.

- **Status:** Active
- **Date:** 2026-10-17
- **Made by:** Team
- **Source:** [DEC-006](#dec-006) and [the on-device feasibility verdict](research/on-device-feasibility.md#verdict)
- **Why:** [DEC-006](#dec-006) already ships the first release on Android, because the `Customer` has no iOS device to test. The slice on `main` is Kotlin 2.0.21 with Android Gradle Plugin 8.7.3, Gradle 8.11.1, `minSdk` 26, and `compileSdk` 35. Platform text-to-speech fits the spoken cues and the short stat answers. Gemma stays a candidate until a phone spike measures it, so this release does not depend on it.

## DEC-010

Keep navigation outside the remaining course weeks.

- **Status:** Active
- **Date:** 2026-10-17
- **Made by:** Customer
- **Source:** [the Week 3 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-03/meeting-report.md#decisions)
- **Why:** changing course mid-run is navigation, and the remaining weeks are too short; the helper should report what already happened.

## DEC-011

Speak a missing stat once, then omit it until it is available again.

- **Status:** Active
- **Date:** 2026-10-17
- **Made by:** Customer
- **Source:** [the Week 3 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-03/meeting-report.md#decisions)
- **Why:** repeating "not available" every three minutes is annoying; say it once, then only report what the phone has until the missing value returns.

## DEC-012

Answer off-topic questions with a polite focus-on-running reply.

- **Status:** Active
- **Date:** 2026-10-17
- **Made by:** Customer
- **Source:** [the Week 3 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-03/meeting-report.md#decisions)
- **Why:** the coach must stay on running stats; a short "focus on running, we will talk later" style reply is better than inventing an answer or going silent without guidance.

## DEC-013

Keep a three-minute spoken stats cadence for the MUP.

- **Status:** Superseded in part by [DEC-036](#dec-036), which made the cadence the runner's to set on 2026-11-14. Three minutes remains the default, so this decision still describes what the product does until a runner changes it.
- **Date:** 2026-10-17
- **Made by:** Customer
- **Source:** [the Week 3 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-03/meeting-report.md#decisions)
- **Why:** three minutes matches the repository screenshot and is enough for the simple product; a configurable cadence can wait.

## DEC-014

Affirm interval effort cues and silence on steady.

- **Status:** Active
- **Date:** 2026-10-17
- **Made by:** Customer
- **Source:** [the Week 3 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-03/meeting-report.md#decisions)
- **Why:** with the phone in a pocket he wants spoken jog / harder / easier when effort changes, and no unnecessary effort prompts when effort stays the same; stats may still speak during a steady run.

## DEC-015

Affirm pocket start and stop without motion detection.

- **Status:** Active
- **Date:** 2026-10-17
- **Made by:** Customer
- **Source:** [the Week 3 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-03/meeting-report.md#decisions)
- **Why:** volume keys for interval and steady are acceptable; motion detection on phones is unreliable. A spoken "start the session" remains welcome later.

## DEC-016

Prefer an on-device model for spoken intent; keywords are the backup.

- **Status:** Active
- **Date:** 2026-10-17
- **Made by:** Customer
- **Source:** [the Week 3 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-03/meeting-report.md#decisions)
- **Why:** there are too many ways to ask for the same stats for a brittle keyword list alone; try a small on-device model first, and fall back to keywords if that path does not fit.

## DEC-017

Affirm [US-01](https://github.com/Running-Coach-App/running-coach-app/issues/37) from the Week 4 demonstration.

- **Status:** Active
- **Date:** 2026-10-23
- **Made by:** Customer
- **Source:** [the Week 4 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-04/meeting-report.md#story-verdicts)
- **Why:** he heard a session start, interval effort cues, and a stop in the shared demo and said the audio part was good; pocket volume-key start and stop were not exercised with him on his own phone in this meeting.

## DEC-018

Affirm [US-02](https://github.com/Running-Coach-App/running-coach-app/issues/38) on audio and require the same stats on screen.

- **Status:** Active
- **Date:** 2026-10-23
- **Made by:** Customer
- **Source:** [the Week 4 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-04/meeting-report.md#story-verdicts)
- **Why:** the spoken time and missing-distance handling in the demo sounded fine for a first usable product, and he wants what the coach says also shown on the phone while he asks and while it answers.

## DEC-019

Affirm [US-03](https://github.com/Running-Coach-App/running-coach-app/issues/39) for the first usable product.

- **Status:** Active
- **Date:** 2026-10-23
- **Made by:** Customer
- **Source:** [the Week 4 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-04/meeting-report.md#story-verdicts)
- **Why:** he heard "Jog." and "Hard." in the demo and treated the coaching audio as acceptable for the first cut.

## DEC-020

Affirm [US-04](https://github.com/Running-Coach-App/running-coach-app/issues/40) for the first usable product.

- **Status:** Active
- **Date:** 2026-10-23
- **Made by:** Customer
- **Source:** [the Week 4 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-04/meeting-report.md#story-verdicts)
- **Why:** stat questions and off-topic replies in the demo were good enough to keep using the app; he would like more varied wording when the same stat question is asked twice, but called that a nice-to-have rather than a blocker.

## DEC-021

Install only from a build the `Customer` makes from the repository.

- **Status:** Active
- **Date:** 2026-10-23
- **Made by:** Customer
- **Source:** [the Week 4 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-04/meeting-report.md#decisions)
- **Why:** he will not install an APK received outside the repository, for example over Telegram, and will clone the repository and build the APK himself so he knows what is on his phone.

## DEC-022

Proceed with on-screen run stats in the next increment.

- **Status:** Active
- **Date:** 2026-10-23
- **Made by:** Customer
- **Source:** [the Week 4 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-04/meeting-report.md#decisions)
- **Why:** after the demo he told the team to go ahead and show on the phone the data he hears, and rated seeing the stats on screen as more important than polishing phrasing for the first usable product.

## DEC-023

Leave the product name and the logo with the team.

- **Status:** Active
- **Date:** 2026-10-31
- **Made by:** Customer
- **Source:** [the Week 5 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-05/meeting-report.md#decisions)
- **Why:** he had no name or logo of his own and said the team may name the product anything it wants.

## DEC-024

Title the run screen Run, matching the selected tab, and show the session kind separately.

- **Status:** Active
- **Date:** 2026-10-31
- **Made by:** Customer
- **Source:** [the Week 5 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-05/meeting-report.md#decisions)
- **Why:** History and Profile keep the same word on the tab and on the heading, and showing Interval as the heading made him unsure where he was.
- **Task issue:** [#202](https://github.com/Running-Coach-App/running-coach-app/issues/202)

## DEC-025

Label the session actions Interval and Steady, without the word Start.

- **Status:** Active
- **Date:** 2026-10-31
- **Made by:** Customer
- **Source:** [the Week 5 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-05/meeting-report.md#decisions)
- **Why:** Start interval and Start steady read as if Start were the action, and Stop already pairs with the session kind; Interval, Steady, and Stop are enough.
- **Task issue:** [#202](https://github.com/Running-Coach-App/running-coach-app/issues/202)

## DEC-026

Show time, pace, and distance without a typed question, and replace Ask with a microphone on/off control.

- **Status:** Active
- **Date:** 2026-10-31
- **Made by:** Customer
- **Source:** [the Week 5 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-05/meeting-report.md#decisions)
- **Why:** stats are the only answer the typed box can produce, so making him ask is a menu with one item; a microphone he can turn off also stops the app listening while he talks to someone.
- **Task issue:** [#202](https://github.com/Running-Coach-App/running-coach-app/issues/202)

## DEC-027

Take the product's quality bar from Play Store publishing rules that fit the remaining weeks, and add a repository security scanner the Customer can run.

- **Status:** Active
- **Date:** 2026-10-31
- **Made by:** Customer
- **Source:** [the Week 5 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-05/meeting-report.md#decisions)
- **Why:** he does not want a private quality set invented for the course; Play Store already meters battery, CPU, and background behaviour, and a scanner in the repository is the proof he would run himself before installing.

## DEC-028

Keep finished runs on the device; do not add an account or a server; prefer a file export later.

- **Status:** Active
- **Date:** 2026-10-31
- **Made by:** Customer
- **Source:** [the Week 5 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-05/meeting-report.md#decisions)
- **Why:** login and a remote store add security and compliance work the remaining weeks cannot take; if he deletes the app without exporting, losing the history is acceptable, and a comma-separated export later is his problem rather than the product's.

## DEC-029

Treat the on-screen first iteration as good enough to continue, with the labelling and microphone changes above.

- **Status:** Active
- **Date:** 2026-10-31
- **Made by:** Customer
- **Source:** [the Week 5 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-05/meeting-report.md#story-verdicts)
- **Why:** he said the screenshots look pretty good for a first iteration, then named the heading, the session labels, the always-visible stats, and the microphone as the changes to make next.

## DEC-030

Collect usage and performance metrics, enabled by default, with a runner opt-out.

- **Status:** Active
- **Date:** 2026-11-07
- **Made by:** Customer
- **Source:** [the Week 6 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-06/meeting-report.md#decisions)
- **Why:** even a localised Android build needs those records for development and for usability studies; Google already collects crash metrics, and a runner who is not comfortable sending the data can refuse.
- **Task issue:** [#208](https://github.com/Running-Coach-App/running-coach-app/issues/208)

## DEC-031

Sending those metrics off the device is allowed; it is not an account or a run-history server.

- **Status:** Active
- **Date:** 2026-11-07
- **Made by:** Customer
- **Source:** [the Week 6 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-06/meeting-report.md#decisions)
- **Why:** there is still no joint database in the cloud and finished runs still stay on the phone, per [DEC-028](#dec-028); application performance data and usage data are a different class, and a runner who does not want them sent can opt out.
- **Task issue:** [#227](https://github.com/Running-Coach-App/running-coach-app/issues/227)

## DEC-032

Show whatever the phone's GPS reports; do not try to correct jamming or jumps.

- **Status:** Active
- **Date:** 2026-11-07
- **Made by:** Customer
- **Source:** [the Week 6 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-06/meeting-report.md#decisions)
- **Why:** it is not this product's job to be accurate when GPS is not; a jammed or jumpy fix is still what the phone sees, and the team should look at stride and other sensors rather than querying GPS all the time.
- **Task issue:** none — the running code already uses each fix as the platform delivers it; [`QR-06`](quality-requirements/qr/QR-06.md) and `StabilitySoakTest` guard against smoothing or rejecting jumpy fixes, so this decision needs no further implementation.

## DEC-033

Do not host the Android product on the university virtual machine; an installable build from GitHub is enough.

- **Status:** Active
- **Date:** 2026-11-07
- **Made by:** Customer
- **Source:** [the Week 6 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-06/meeting-report.md#decisions)
- **Why:** the product is an Android application, not a service the runner reaches on the campus network, and local storage already matches [DEC-028](#dec-028).
- **Task issue:** [#227](https://github.com/Running-Coach-App/running-coach-app/issues/227)

## DEC-034

Widen the spoken-question rules rather than add an on-device model, and generate the phrasings with a language model at authoring time, rather than hand-writing them. No model runs in the product: what ships is the generated word list and the rule that matches it.

- **Status:** Active
- **Date:** 2026-11-14
- **Made by:** Customer
- **Source:** [the Week 7 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-07/meeting-report.md#decisions)
- **Why:** he could get an answer for time and nothing else, and asked for stats as a whole and got the off-topic reply. He ruled out the on-device model the team proposed in the meeting, on performance grounds rather than taste: an embedded model is "quite a bit of work, and it will make the performance of the app even worse... it will work for 5 seconds, and then done". The rules approach is not the problem; three of them is.

## DEC-035

Sample the location fix occasionally, against a step or pace detector, rather than holding it for the whole session.

- **Status:** Active
- **Date:** 2026-11-14
- **Made by:** Customer
- **Source:** [the Week 7 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-07/meeting-report.md#decisions)
- **Why:** his twelve-minute run cost 6% of his battery, against 9% for 37 minutes of a game, and his phone grew warm. He accepted the accuracy cost before it was raised: over a couple of hundred steps "the accuracy is not going to be that great anyway". This supersedes the weaker line [DEC-033](#dec-033) left in place, that the fix is held only while a session runs.

## DEC-036

Let the runner set how often the coach speaks the stats line.

- **Status:** Active
- **Date:** 2026-11-14
- **Made by:** Customer
- **Source:** [the Week 7 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-07/meeting-report.md#decisions)
- **Why:** he heard the stats once in about ten minutes and had expected roughly every two, and the effort cues arriving correctly made the gap more obvious rather than less. The interval is a runner's preference, not a constant.

## DEC-037

Put the session's stats and a stop control where they can be reached without unlocking the phone.

- **Status:** Active
- **Date:** 2026-11-14
- **Made by:** Customer
- **Source:** [the Week 7 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-07/meeting-report.md#decisions)
- **Why:** with the pocket controls not working on his phone he had to unlock it to do anything, and other apps put controls on the lock screen. It is also the fix for the one Google criterion the product is known to fail, `Audio_Notification_Style`, because `MediaStyle` is what puts both on the lock screen.

## DEC-038

The README must say what a runner gets from the product and how to start, without the reader having to ask anybody.

- **Status:** Active
- **Date:** 2026-11-14
- **Made by:** Customer
- **Source:** [the Week 7 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-07/meeting-report.md#decisions)
- **Why:** the most motivated reader this repository has could not work out what to do with it, and asked an AI assistant instead. Every usability participant recruited from here on arrives the same way.

## DEC-039

Run the usability study with a pre-test questionnaire and a post-test questionnaire, on more than one participant.

- **Status:** Active
- **Date:** 2026-11-14
- **Made by:** Customer
- **Source:** [the Week 7 validation meeting](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-07/meeting-report.md#decisions)
- **Why:** he described the method he expects, unprompted and in the same shape [UT-01](usability-tests/ut-01/README.md) already has, and said plainly what it is for: "the app is not as important as you practicing creating questionnaires... talking to users, processing messy responses". He offered himself as one respondent and immediately added that one is not enough.

## DEC-040

Do not hear a question while the coach is speaking. The runner asks after the line finishes.

- **Status:** Active
- **Date:** 2026-11-21
- **Made by:** Team
- **Source:** [#250](https://github.com/Running-Coach-App/running-coach-app/issues/250)
- **Why:** the recogniser stayed open while the speaker talked, so the coach transcribed its own stats line as a runner's question. Closing it for the length of a spoken line stops that. A question asked during the line is missed; hearing the coach compete with itself was worse.

## DEC-041

Do not count the `Customer` as a `UT-01` respondent. Run the study with other runners and show him that report.

- **Status:** Active
- **Date:** 2026-11-28
- **Made by:** Customer
- **Source:** [the Week 9 meeting report](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-09/meeting-report.md#previous-open-questions)
- **Why:** in Telegram on 2026-11-28 he asked someone other than himself to try the app and go through the usability study, because he proposed the features and is biased. As the `Customer` he wants that report from real users, to see whether the ideas are right or wrong, which direction to take, and whether the project has merit. The same morning he cancelled the Sprint 9 review while travelling and said he would reinstall the app and do his best to give an honest opinion as a user, separately from the counted study.

## DEC-042

No further meeting for the Sprint 10 review and handoff. He has seen the final presentation and the final application.

- **Status:** Active
- **Date:** 2026-12-04
- **Made by:** Customer
- **Source:** [the Sprint 10 meeting report](https://github.com/Running-Coach-App/running-coach-app/blob/main/reports/week-10/meeting-report.md#summary)
- **Why:** on Telegram on **2026-12-04** he said he did not see a need for another meeting after the team's final presentation and after he had seen the final version of the application. He asked each student to write a project reflection with actionable items for the next project, not only good-or-bad judgement. That is not a recorded run of `UAT-01` to `UAT-03` on `REL-10` and not an explicit accept-or-refuse of the [handoff package](https://github.com/Running-Coach-App/running-coach-app/blob/main/handoff.md); formal handoff acceptance stays pending until the team asks and records an answer.
