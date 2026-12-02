# Permissions and boundaries plan

Written in plain words with the BUS 4498 Agent Builder Kit. Our AI assistant builds it following `runtime/permission-rules.md`. Where this plan and our task specifications disagree, this plan wins.

- Agent: ItemTrace helps CSULB students report lost or found items. The agent checks that each report is complete, standardizes it, and searches for possible matches; strong matches go to a human reviewer, and only after approval does the agent notify the student — anything unclear or risky is paused for a human to handle. (`our_team_agent`)
- Owner, who answers for this agent: Alyssa Lu
- Written on: December 1, 2026

## 1. May (on its own)

| # | Action |
|---|---|
| 1 | Read lost and found reports that students submit |
| 2 | Standardize a report: put its category, colour, and wording into the standard lists |
| 3 | Search open reports of the opposite type for possible matches |
| 4 | Score each possible match and save the score and the reasons |
| 5 | Close a report as "No Match Found" when no candidate reaches the minimum score |

## 2. May, with a limit

| # | What | The limit | Kind | Who can change it |
|---|---|---|---|---|
| 1 | Send a "possible match" notification | One for each approved match, and at most 20 in any 24 hours; after that it waits until tomorrow | A number a reviewer can change in the app | A signed-in reviewer, in the app, with a reason |
| 2 | Run matching and send notifications on its own | On. Off: new reports are saved, but matching and notifications wait for a reviewer | A switch a reviewer can flip in the app | A signed-in reviewer, in the app, with a reason |
| 3 | Send a possible match to the review queue | Only the single strongest match, and only when its score is 0.3 or higher | A number a reviewer can change in the app | A signed-in reviewer, in the app, with a reason |
| 4 | Look at candidate reports in one match search | At most 10, oldest first | A number a reviewer can change in the app | A signed-in reviewer, in the app, with a reason |

## 3. Ask first (hold for a person)

| # | When | What the agent does instead |
|---|---|---|
| 1 | A report is missing a required field, or its date, time, or contact method is not valid | The report waits as an exception case, and a reviewer asks the student for what is missing |
| 2 | A report looks like a scam or a duplicate, or the description is unclear | The case waits for a reviewer; the agent does not guess |
| 3 | The agent is not sure a notification was delivered | It does not send it again; the case waits for a reviewer to check |
| 4 | The agent would need to do anything that is not on its May list | It stops and waits for a person to decide |

## 4. Never

| # | Never | Where it is enforced |
|---|---|---|
| 1 | Send a notification for a match that no reviewer approved | Code and a database rule |
| 2 | Show one student's contact details to another student | Code |
| 3 | Change or override a reviewer's decision | A database rule |
| 4 | Delete a report or any other record | Code and a database rule |
| 5 | Send the same notification twice for the same match | A database rule |
| 6 | Act while it is paused | Code |

## 5. Who signs off

| Decision | Who | How |
|---|---|---|
| Whether a possible match is real and the student is notified | A signed-in reviewer | Approve, Reject, or Request More Information in the review queue; the decision and the reason are saved |
| An exception case: an incomplete, duplicate, or possible scam report | A signed-in reviewer | Reviews the case and chooses the follow-up; the case stays paused until then |
| A change to the validation or matching rules | Only the builders | A builder edits the rules; the agent cannot change its own rules |

## The off switch

Alyssa Lu, or any signed-in reviewer, can pause the agent in the app. While it is paused, the agent still saves new reports, but it runs no matching and sends no notifications until a reviewer resumes it.

## How mistakes are reported

Every action the agent takes is logged with its reasons. A student or a reviewer can flag a case as a mistake; the flagged case is paused, the owner is told, and the team checks the log before the agent touches that case again.

## Rules we keep

- Every permission starts off. The agent may do only what this plan lists under *May* and *May, with a limit*.
- Writing a permission down does not enforce it. Every limit and every *Never* is enforced in code or in a database rule, never in instructions alone.
- A limit a person may change is a setting with an owner and a reason, which the code reads on every run.
- Asking means holding, not guessing: the record waits with a plain reason that names what is missing.
- A sign-off is a click in the app, recorded with who and when. A chat message is not a sign-off.
- Test mode never acts: with `dry_run`, the agent decides but saves nothing.
