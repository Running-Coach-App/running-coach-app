# AI usage — Week 09

## Tools

- **sirjaey:** Claude Code, driven from a terminal and attached to this repository.
- **Ezekiel-Gadzama:** TO COMPLETE BY EZEKIEL-GADZAMA BEFORE MERGE: the tool, and what it was used for on [#289](https://github.com/Running-Coach-App/running-coach-app/issues/289), [#290](https://github.com/Running-Coach-App/running-coach-app/issues/290) and [#294](https://github.com/Running-Coach-App/running-coach-app/issues/294).

No other AI tool was used.

## What we used it for

Reading Assignment 9 and the requirement pages it links at the commit the course pinned, and planning the sprint against them: `SPRINT-09` and the provisional `SPRINT-10` ([#296](https://github.com/Running-Coach-App/running-coach-app/pull/296)), and the task issues #285–#295.

Drafting the three acceptance tests ([#297](https://github.com/Running-Coach-App/running-coach-app/pull/297)) from what the code supports. A team member corrected one draft: the app has a voice command to stop a session, which the tool had missed.

Writing the meeting script ([#298](https://github.com/Running-Coach-App/running-coach-app/pull/298)), the report scaffold ([#300](https://github.com/Running-Coach-App/running-coach-app/pull/300)) and the missing-review record ([#301](https://github.com/Running-Coach-App/running-coach-app/pull/301)).

Cutting `REL-09`: building the release variant locally on Gradle 9.9.2 before tagging, pushing the tag, and checking the published APK's permissions, debuggable flag, compiled addresses and signature ([#302](https://github.com/Running-Coach-App/running-coach-app/pull/302), [#307](https://github.com/Running-Coach-App/running-coach-app/pull/307)).

Producing the participant questionnaire as a printable form from `surveys.md`, then computing SUS and SEQ from the completed sheets and writing the sanitized `UT-01` results and session notes ([#306](https://github.com/Running-Coach-App/running-coach-app/pull/306)) and the findings' task issues #303–#305.

Drafting this report's sections ([#308](https://github.com/Running-Coach-App/running-coach-app/pull/308)), and drafting messages to the `Customer` that a team member reviewed and sent.

## What we did with the output

Every requirement check was run against the repository or the product before it was written down, and where the evidence was missing the tool said so instead of filling the gap. It flagged that one participant was outside the study's profile, so that session is not counted. With no observer's sheet, it reported task outcomes as not observed rather than inferring them, so `QR-09` stays `Not verified`. It also flagged that two participants' sheets shared a sentence word for word, for the team to check against the recordings.

Each pull request was reviewed by the team member who ran the session and approved by a second member before merge.

## Usability material given to an AI tool

**The four completed `UT-01` questionnaires were given to the tool**, to compute SUS and SEQ and draft the sanitized results. Their file names carried participants' first names; the tool was told not to repeat them, and nothing identifying went into the repository: the results, session notes and issues use participant codes only, and no quote is published. The raw sheets, consent records and identity mapping belong in the private usability-data repository. No recording was given to the tool.

## What was not used

The tool listed the private usability-data repository's folders and edited its `recordings.md` to record the recordings folder's owner and access. It read no participant data there. No credential was given to or read by it. The campus VM's address was read from a published build only to write the private Moodle submission, and is in no repository file. No session, meeting, or customer conversation was simulated.
