# Hosting plan

Written in plain words with the BUS 4498 Agent Builder Kit. Our AI assistant turns it into a GitHub Pages website and a Supabase backend, following `runtime/hosting-rules.md`. Where this plan and our task specifications disagree, this plan wins.

## Our project

- GitHub repository: https://github.com/bella940118-lgtm/-BUS4498_Team_Build
- Our agent’s folder: `our_team_agent` (our plans are in `our_team_agent/runtime/`)
- Supabase project: https://vymksytzzgoxonfvvgzj.supabase.co
- Owner of the repository and the Supabase project: Bella Chu
- Teammate: Alyssa Lu, a collaborator on GitHub and a Developer in the Supabase organization
- We say “I’m working on it” and “pushed” in: (to decide). One of us works at a time.

## What our agent does

ItemTrace helps CSULB students report lost or found items. The agent checks that each report is complete, standardizes it, and searches for possible matches; strong matches go to a human reviewer, and only after approval does the agent notify the student — anything unclear or risky is paused for a human to handle.

## Our tasks

Use the tasks in our task specifications: `our_team_agent/agent/workflow-of-tasks.md` and `our_team_agent/agent/task-specs/`.

## Who can see or change what

Students can submit lost or found reports and see only their own reports and their status. Reviewers can see all reports and the evidence for a possible match, and can approve, reject, or request more information; only an approved review can trigger a notification. The agent never shows one student's contact details to another student, and it cannot change a reviewer's decision. Only our team can change the agent's rules, and a reviewer can pause the agent at any time.

## External tools and applications

| # | Tool or application | What the agent uses it for | What it does with it | Most sensitive data it touches | How it connects |
|---|---|---|---|---|---|
| 1 | Email service | Sends the "possible match" notification to the student after a reviewer approves the match | Sends with it | Confidential | An API key (in Supabase Secrets) |

## Files people upload

None.
