# Requirements Quiz — workflow reference

Entry point: `/jl-quiz-requirements`. This is the Requirements Quiz
workflow, driven by the `jl_quiz_requirements` configuration block
(`jl_quiz_requirements.quiz_mode`, `plan_destination`,
`file_storage_location`), resolved through `jl-config` as described in
`jl-quiz/SKILL.md` BLOCKER 0.

The workflow is conversational (Mode A, in-chat interview by default): ask
one decision at a time and wait for the user's answer before the next one.

## State the goal model (AC009, AC010)

The agent derives a goal model: a one-line objective plus the things the
user is trying to achieve. Facts answerable from the repository are
resolved by the agent itself — they are never put to the user as decisions.

The agent then **states its goal model for the user to review** (AC009):

> "My goal model of this is: <objective> — the things the user is trying to
> achieve: <brief list>. Please confirm or correct it."

**The user can confirm or correct the agent's goal model** (AC010):

1. If the user confirms — the stated model is the starting point of the
   Requirements Quiz record.
2. If the user corrects it — the agent records the corrected model as the
   opening of the record (decisions the user adds in the correction are
   part of it). The agent does not silently re-derive; it restates the
   corrected model and moves on.

## Confirmed requirements (AC001, AC003)

For each question the agent asks, the user gives answers. For each answer:

1. Record the user's wording as a confirmed requirement.
2. Assign stable IDs at capture, sequentially and zero-padded — `REQ001`,
   `REQ002`, ... (AC003: stable IDs assigned to captured requirements;
   later phases re-read the record without renumbering).
3. Only requirements the user confirms are captured (AC001: the Requirements
   Quiz captures user-confirmed requirements). A requirement the agent
   stated as its own guess is not a confirmed requirement — it is moved to
   acknowledged open questions or recorded as open, never to the confirmed
   list.

Capture the record as the confirmed requirements list with their IDs.

## Acknowledged open questions (AC002)

The agent raises the open questions that matter most (a handful, say
three to five). The user may acknowledge an open question — a brief
statement of awareness or an explicit acknowledgement. Acknowledged open
questions are recorded as a separate list: "Acknowledged open questions",
with the user's acknowledgement noted against each item
(AC002: the Requirements Quiz records acknowledged open questions).

Open questions the user neither acknowledges nor rejects in this session
are not recorded.

## Link to the map's fog of war (AC004)

When the agent is working under a Recon map (the user says so, or the map
is known from the session) and the user's answers do not resolve some
acknowledged open question, the agent appends that open question to the map
as a new fog-of-war line or a note on an existing item, linked with the
provider-native link (GitHub `#nnn` or `https://.../issues/nnn`,
Azure DevOps `AB#nnn`, or a Markdown link) — never a floating reference
(AC004: the Requirements Quiz links unresolved questions to map fog).

If there is no map in play, this step is skipped.

## Assign an owner to every requirement and question

Before the quiz is complete, route every confirmed requirement and every
unresolved question or requirement to a ticket that owns its next outcome.
Record the item ID, disposition, provider-native ticket link, and owner detail
in a Requirement Ownership table in the quiz.

- If the user has fully answered a requirement and it is understood well enough
  to implement, link it to the relevant acceptance criterion on an
  Implementation ticket. The Implementation ticket is usually a sub-issue of
  the inciting issue or the relevant implementation ticket.
- If the requirement is not understood or a question remains unanswered,
  create a linked investigation owner. Use a Research, Prototype, or further
  Requirements Quiz ticket under the Map as appropriate. If the uncertainty is
  broad enough to need its own destination and frontier, create a new Map.
- Keep unresolved questions in Map Fog of War as required by AC004, but a fog
  entry alone is not an owner ticket. Link the fog item to both the source quiz
  and the investigation ticket.
- Do not mark the quiz `Done` while any requirement or question lacks an owner.
  A proposed ticket without a created, linked ticket is not an owner.

Example:

| Item   | Disposition    | Owner ticket                                                         | Owner detail                                                                               |
| :----- | :------------- | :------------------------------------------------------------------- | :----------------------------------------------------------------------------------------- |
| REQ001 | Implementation | [Implementation: Add profile export](https://example.com/issues/123) | AC003                                                                                      |
| Q1     | Investigation  | [Research: Compare export formats](https://example.com/issues/124)   | Determine supported formats; [Map fog item](https://example.com/issues/100#issuecomment-1) |

## Shared acceptance criteria format (AC026, AC027, AC028, AC029)

Both Quiz workflows produce acceptance criteria in the shared format:
one independently checkable outcome per criterion, with a unique
sequential ID in the form `AC001:` numbering sequentially within each
ticket or record (AC026, AC027, AC028, AC029). The Requirements Quiz
records captured requirements with `REQ001`-style sequential IDs (AC003).

## Wrap-up

Restate the objective plus every captured requirement and every
acknowledged open question and stop for the user's confirmation — the
shared-understanding rule of `jl-quiz/SKILL.md`.

Checklist:

- Has the user confirmed understanding? Has that been recorded?

- Have all questions been addressed? Has the resolution been recorded?

- Have all discovered requirements been captured as acceptance criteria
  on an implementation ticket?
  - Does the requirement have a link to the implementation ticket?
  - Does the link specify the relevant acceptance criteria on the
    implementation ticket?

- Does every confirmed requirement and unresolved question have a linked
  owner ticket and an owner detail (the implementation AC or investigation
  outcome)?

- For unresolved items, does the Map fog link point to the investigation
  owner as well as the source quiz? A fog entry alone is not ownership.

- If any item has no created owner ticket, has the quiz stayed open?

- If a question could not be fully resolved or a requirement could not be
  fully explored...
  - Has its investigation ticket been created and linked as owner?
  - Is the reason and investigation outcome captured in that ticket?

- Are all the requirements consise, well-formatted and human readable?

- Is the map up to date? Is it well-ordered?
  - Consider the map body content
  - Consider the issue management provider ticket ordering and relationships
