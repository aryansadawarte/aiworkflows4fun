# AI workflows I made for fun

Claude skills and agents I've built to automate real tasks in my own life: travel, job hunting and running a small food content account. Each one started as something I was doing by hand, broken down into steps, and turned into instructions an AI agent can follow reliably.

These aren't code projects. They're agent workflows written as structured natural-language instructions (Claude "skills" and Projects). The design work is in scoping the problem, choosing the tools, writing the guardrails and building in checks so a human stays in the loop.

## What's here

| Workflow | What it does | Tools it uses |
|---|---|---|
| [Holiday fare tracker](skills/holiday-fare-tracker/SKILL.md) | Turns a loose request like "Melbourne after Boxing Day, must be there for NYE" into exact date windows, then sets up a daily scheduled check that reports the cheapest valid fare | Scheduled tasks, built-in browser (Google Flights), web search fallback, push notifications |
| [LinkedIn job matcher](skills/linkedin-job-matcher/SKILL.md) | Reads my resume, confirms target skills, roles and locations, searches LinkedIn, scores each role 0–100 against a weighted rubric, then drafts a tailored resume and cover letter for the roles I pick | Browser, structured questions, Word document generation |
| [Job tracker updater](skills/update-job-tracker/SKILL.md) | Reads my LinkedIn "Applied" list and merges it into my Excel job tracker without overwriting anything I've typed in myself | Claude in Chrome, JavaScript extraction, local file access, Excel |
| [Lunchbreak Chef agent](agents/lunchbreak-chef/README.md) | A content assistant for my Instagram food account, with persistent memory so it builds on past sessions | Claude Project, memory, vidIQ connector |

## Design principles I use

- **Read-only by default.** The agents research and report. They never book, apply, message, sign in or accept terms on my behalf without asking me first.
- **Human in the loop.** Every workflow ends with something I check before it matters, like a shortlist, a draft or a summary of changes.
- **Truth checks.** The job matcher won't put a claim, metric or date on a resume unless it's already in my verified master resume, and it won't inflate one.
- **Fail safely.** Each skill says what to do when a tool breaks (a CAPTCHA, a sign-in wall, an offline browser, a file that's open in Excel). The answer is to stop and tell me, not to work around it.
- **Never overwrite human work.** The tracker merge keeps my own notes and outcomes, and flags removed listings instead of deleting them.

## How to use

The skills are written for Claude (claude.ai and the Claude desktop app). Add a `SKILL.md` as a skill in your account, then ask for the task in plain language, e.g. "I want to go to Melbourne around New Year". Paths and personal details are specific to my setup, so adapt them to yours.
