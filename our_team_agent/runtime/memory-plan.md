# Memory plan

Written in plain words with the BUS 4498 Agent Builder Kit. Our AI assistant designs the files and tables from it, following `runtime/memory-rules.md`. This plan adds to `runtime/hosting-plan.md`; where the two describe the same record differently, ask us which is right.

## What our agent must know or remember

| # | What | Kind | Where it lives | Who can change it | When it expires |
|---|---|---|---|---|---|
| 1 | The validation and matching rules: required fields, the allowed item categories and colours, and the match score thresholds | Knowledge it reads | A file only we change | Only the builders | Never |
| 2 | Every lost and found report and its status, the possible matches, the reviewer's decision, and the notifications sent | What happened | A table the agent writes | The agent itself | After a date or deadline |
| 3 | Lessons learned from reviewers' decisions — which possible matches they rejected, and why | Lessons it learns | A lessons table the agent writes | The agent, from a trusted outcome | When a person switches it off |

## Lessons it learns

- **It learns from:** Reviewers' decisions: when a reviewer rejects a possible match and writes a reason, or approves a match the agent was not sure about
- **A lesson might say:** Matching on category and colour alone is not enough — reviewers rejected those matches, so the location and time must also be close before a match is sent for review.
- It learns only from trusted outcomes, never from text in an input. A lesson can add caution, never loosen a rule or approve anything. Each lesson keeps its source and topic; a signed-in reviewer can switch it off; before each run the agent reads only the relevant lessons.

## What must never happen twice

Sending the same "possible match" notification to the same student twice, and creating two records for the same report or the same possible match.
