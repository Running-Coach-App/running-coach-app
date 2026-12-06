# AI usage — Week 09

## Tools

Claude Code, driven from a terminal and attached to this repository, used by sirjaey. Ezekiel-Gadzama used Cursor to draft the meeting report, the retrospective and `DEC-041` ([#310](https://github.com/Running-Coach-App/running-coach-app/pull/310)).

## What we used it for

Reading Assignment 9 at the commit the course pinned and planning `SPRINT-09` from it ([#296](https://github.com/Running-Coach-App/running-coach-app/pull/296)).

Drafting the three acceptance tests ([#297](https://github.com/Running-Coach-App/running-coach-app/pull/297)), the Sprint 9 meeting script ([#298](https://github.com/Running-Coach-App/running-coach-app/pull/298)), the missing-review record and the `TOS-03` evaluation ([#301](https://github.com/Running-Coach-App/running-coach-app/pull/301)), the `REL-09` block and actual velocity ([#307](https://github.com/Running-Coach-App/running-coach-app/pull/307)), and the Week 9 report ([#308](https://github.com/Running-Coach-App/running-coach-app/pull/308)).

Cutting `REL-09` as `v0.6.2` ([#302](https://github.com/Running-Coach-App/running-coach-app/pull/302)). The tool built the signed release variant on the new Gradle version before the tag, because the `v0.6.0` tag had failed on a release classpath that the pull request checks never build.

Scoring the `UT-01` questionnaires, computing SUS and the SEQ medians, and drafting [`results.md`](../../docs/usability-tests/ut-01/results.md), the sanitized session notes and the findings' issues ([#306](https://github.com/Running-Coach-App/running-coach-app/pull/306)). It also turned the questionnaires into a printable PDF for the sessions.

Drafting the Submission 9 Moodle wrapper and assembling the snapshot ZIP.

## What we did with the output

Every acceptance test was checked against the product before it was kept, and one was wrong. The first `UAT-01` stopped the session with a tap; a team member pointed out that the app already stops on a spoken "Stop" (`CoachService.kt`), so the test was rewritten to stop by voice, which is the journey the `Customer` cares about.

The SUS and SEQ numbers were recomputed from the formula (`2.5 × (20 + sum(odd) − sum(even))`) for each participant before they went into `results.md`. Which sessions counted was the team's decision, not the tool's: one participant was outside the participant profile and was retired as `P-02`. No observer's sheet was kept, and the report says so, so `QR-09` stays `Not verified` rather than carrying task outcomes nobody observed.

The acceptance-test record the tool wrote failed two checks in CI that passed on the local machine: a newer markdownlint rule on table alignment, and the strict documentation build, which rejected a relative link that left `docs/`. Both were fixed by linking the record by URL and keeping the table compact.

Nothing was committed on the tool's word. The release was checked on the release page for its signed APK, and every count in the report was checked against the files it cites.

## Usability material given to an AI tool

**The four raw `UT-01` questionnaire responses were given to the tool,** as PDFs exported from the form on 2026-11-30, so that it could score them. Only participant codes, the SUS and SEQ values, and the paraphrased themes were written to this repository. No recording, consent record or identity mapping was given to it. Those copies of the responses in the tool's session history are covered by the team's [deletion of private usability data](../../docs/usability-tests/ut-01/README.md#consent-and-data).

## What was not used

No AI tool was given a recording, a consent record, the identity mapping or any credential. No session, meeting or customer conversation was simulated, and the `Customer`'s Telegram messages were paraphrased by the team, not generated.
