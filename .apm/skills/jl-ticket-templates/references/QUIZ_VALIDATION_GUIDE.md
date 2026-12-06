# Quiz Validation Guide

This guide covers Requirements and Understanding Quizzes.
Shared fields and lifecycle rules are in `SHARED_BASE_SCHEMA.md`.

## Requirements Quiz

Use type `quiz-requirements`. At creation, require an objective, scope,
neutral Decision Statement, questions, and at least three checkable criteria.
Do not preselect answers or add reasoning for undecided choices.

At resolution, record confirmed requirements and every unanswered question.
Give each open question a sequential ID (`Q1`, `Q2`, etc.), full text, a Map
Fog of War link, and user acknowledgement.
Keep `recon:open-questions` while any question remains, even if the Quiz
closes. Remove it only when none remain. Record an empty list when all are
resolved.

Log each unanswered question when it surfaces, not only at resolution. Add
the same ticket-local ID and full text to the Map Fog of War as a **what** or
**how** item. Link the item back to the originating Quiz. The Map is the
canonical question log. Require the user to confirm both the captured
requirements and the acknowledged open-question list before `Done`.
Acknowledged open questions do not prevent closure. When a question is
answered, move the decision to the appropriate record or follow-up ticket.
Then clear the stale fog.
A `Done` Quiz without confirmation of the open-question list is invalid.

The resolution data uses `openQuestions: [{ id, text, mapFogUrl, acknowledged }]`.
The ticket body repeats each ID, question, and link in the Open Questions
section.

Every confirmed requirement and unresolved question must also have one or
more linked owner tickets before the Quiz is `Done`. Record each routing in
the Requirement Ownership section:

- A confirmed and sufficiently understood requirement links to an
  Implementation ticket and the specific acceptance criterion that implements
  it. The Implementation ticket is usually a sub-issue of the inciting issue
  or a relevant Implementation ticket.
- An unresolved question or requirement that is not understood links to a
  created investigation ticket. Use Research, Prototype, or another
  Requirements Quiz under the Map as appropriate. Use a new Map when the
  uncertainty needs its own destination and frontier.
- Keep each unresolved question linked from the Map Fog of War to both the
  source Quiz and its investigation owner. A fog entry records the question;
  it does not own the work.
- Do not mark the Quiz `Done` while any requirement or question lacks a
  created, linked owner. A proposed follow-up ticket without a provider-native
  link is not an owner.

The ownership record uses
`requirementOwners: [{ itemId, disposition, ownerTicketUrl, ownerDetail }]`.
Each `itemId` must match a confirmed requirement or open question recorded in
the Quiz. Use `disposition: "implementation"` and put the specific AC ID in
`ownerDetail` for a confirmed requirement. Use
`disposition: "investigation"` and state the expected investigation outcome
for an unresolved item.

## Understanding Quiz

Use type `quiz-understanding`. At creation, state the agent's Goal Model,
offer two to five optional topic-related Questions, explain why a check may
help, and provide at least three checkable criteria.

When checked, record the user's responses and any mismatch or clarification.
A skip needs the user's choice and reason. A defer needs the user's choice and
reason and keeps the ticket open in `Ready` or `In Progress`. A skipped `Done`
ticket without the user's choice recorded is invalid; do not invent answers
for a skipped check.

## Criteria

Each acceptance criterion is a separate checklist item with a unique, sequential ID starting at `AC001:`.
