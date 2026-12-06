# AI usage — Week 10

## Tools

sirjaey used Claude Code, driven from a terminal and attached to this repository. ObeTech1 used OpenAI ChatGPT with Codex in ChatGPT Work for the reflection and this report ([#316](https://github.com/Running-Coach-App/running-coach-app/issues/316), [#320](https://github.com/Running-Coach-App/running-coach-app/issues/320)). Ezekiel-Gadzama used Cursor to draft the handoff package, the meeting script and report, the UAT record, the retrospective and `DEC-042` ([#327](https://github.com/Running-Coach-App/running-coach-app/pull/327)).

## How we used it

We asked Codex to read the assigned issue criteria, the Assignment 10 requirements and the project's reports, then help draft the project reflection. We checked its factual claims against the linked repository evidence and kept only lessons that the reports support. No private usability data or private meeting material was provided.

sirjaey used Claude Code to read Assignment 10 at the pinned commit and plan Sprint 10, and also to create and assign the Sprint 10 issues, rewrite the README, cut `v0.6.3`, write the `REL-10` block and the final report, apply the link cleanup, and assemble the Moodle wrapper and snapshot. Before the tag, it built the release variant and ran the unit tests locally, because the pull request checks never build the release classpath.

## What worked

Following links from each lesson to the meeting reports and retrospectives made it possible to check the events and turn them into specific practices for another project. The evidence links were checked against the repository before the draft was kept.

## What did not work

The first reflection draft linked to a Week 10 meeting report that does not exist. Checking the repository paths caught the mistake, and the link now points to the Week 9 meeting report. The generated reflection was reviewed against the source reports rather than accepted as fact on its own.

Claude Code ticked "Links in the changed files open in a browser" on the final report's pull request without having opened them; the box was unticked before review. Its first draft of the Week 9 AI usage report held three claims with no record behind them; they were removed after checking git history.

## Usability material given to an AI tool

No raw usability material was given to any tool in Sprint 10. The Week 9 questionnaire PDFs that were still in Claude Code's session history were deleted with the rest of the private data.
