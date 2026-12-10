# Personal agent system

A layered agent system I built on Claude to run my own work: one to-do list, a weekly plan, goal tracking, job applications and everyday messages.

It is built only with Claude skills, connectors (Gmail, Google Calendar), shared documents and scheduled tasks. There is no custom code. The design work is in the skill files: roles, rules, guardrails and the feedback loop.

> **Status:** in daily use since early December 2026. The first weekly review, with the three usage measures below, is on 13 December 2026. Results will be added here.

## The problem

My work was spread over email, calendar, notes and several long-term goals. I spent time every day organising instead of doing, and things slipped. Generic to-do apps did not help, because they wait for me to open them and keep the records myself.

What I wanted:
- One list for everything.
- A plan that comes to me with a proposal, instead of asking me questions.
- Progress on long-term goals made visible, so they do not get lost behind daily tasks.
- No extra record keeping for me. The system reads mail and calendar itself.
- Nothing leaves my accounts without my approval.

## Architecture

```mermaid
flowchart TB
    U([Me]) -- "commands: what now, add, plan the week, break this down" --> PA

    subgraph Schedules[Scheduled tasks]
        S1[Evening proposal<br/>Mon to Thu]
        S2[Friday proposal]
        S3[Weekly proposal<br/>Sunday]
    end
    Schedules --> PA

    PA[Main assistant<br/>coordinates, plans, tracks progress]
    PA --> IA[Inbox agent<br/>reads mail and calendar,<br/>sorts into 5 groups, drafts replies]
    PA --> GB[Goal breaker<br/>splits big goals into milestones<br/>and research / test / decide pieces]
    PA --> AW[Application writing<br/>CVs, cover letters,<br/>fact-checked against my sources]
    IA --> MS[Message style<br/>solution-first emails<br/>and messages]

    IA -- read + create drafts only --> GM[(Gmail)]
    IA -- read only --> GC[(Google Calendar)]

    PA <--> TD[(To-do document<br/>list, progress panel, details, archive)]
    PA --> DS[(Daily summaries)]
    PA <--> LN[(Learning notebook)]

    PA -- "proposal cards: Approve / Change this" --> U
    PA -- "weekly: up to 2 rule changes as a skill update" --> U
    U -- approves --> PA
```

## Layers

| Layer | What it is | What it does |
|---|---|---|
| 1. Me | The only one who decides | Approves plans, drafts, calendar entries and rule changes. |
| 2. Main assistant | A Claude skill | Keeps one list, plans days and weeks, tracks progress per goal, sends proposal cards on a schedule. |
| 3. Specialist skills | Four Claude skills | Inbox agent, goal breaker, application writing, message style. Each has one job and its own list of things it cannot do. |
| 4. Tools and data | Connectors and documents | Gmail and Google Calendar (read, drafts only), a to-do document, a daily summary document, a learning notebook. |
| 5. Rhythm | Scheduled tasks | Evening, Friday and weekly proposals. No other notifications. |

## What each agent does

**Main assistant**
- Keeps one to-do list with a goal, date, owner and status for each task.
- Shows a progress panel per goal: status (on track, started, attention, not looked at), a progress bar where a number exists, weeks left, and the next step.
- Plans the day and the week within the time actually available. Each task gets a time limit (appetite), not an estimate. If time runs out, scope gets smaller.
- Labels each block as Fixed, Must or Flexible. Flexible work is shortened first when space is needed.
- Proposes a "done" definition for each task: "By [time limit] I will have [something visible]."
- Answers short commands: "What now?", "Add", "Close the day", "Plan the week", "Save", "What was X?"

**Inbox agent**
- Reads Gmail and Google Calendar since the last read.
- Sorts everything into 5 groups: Action, Event, Waiting, Info, Maybe later.
- Adds preparation time for interview invitations and flags calendar conflicts.
- Writes Gmail drafts where a reply is needed. It never sends.
- Puts anything it is unsure about under "Questions for you" instead of guessing.

**Goal breaker**
- Runs only for big work (more than one session or week).
- Asks two questions: is the goal clear, and is the path clear?
- If the goal is not clear, proposes two goal sentences. I choose.
- Splits the path into 3 to 6 dated milestones, and turns each unknown into a piece of one of three types: Research, Test or Decide.
- Puts the riskiest piece first. Only one step per goal enters each week's plan.

**Application writing**
- Writes CVs, cover letters and application answers only from my CV, my career reference document and what I say.
- Checks every sentence against those sources before showing a draft, and lists what it was unsure about.

**Message style**
- Used whenever I draft or rewrite a work or practical email or message, including reply drafts from the inbox agent.
- Based on Barbara Minto's Pyramid Principle: the result or the ask comes first, then 2 to 3 short reasons, then the next step.
- Picks one of five patterns: decision request, status update, problem or escalation, business or negotiation, everyday request.
- Checks five exceptions first, where answer-first would be wrong: personal messages, no recommendation yet, a reader without context (a short SCQA intro is added), bad news, and short routine replies.
- Never adds facts, numbers or deadlines I did not give.

## Guardrails

- **Nothing is sent by the system.** No emails, messages or job applications. It only prepares drafts.
- **No calendar changes, invitations, payments or purchases without my approval.**
- **No destructive mail actions.** It does not delete, archive or mark mail as read, click links or unsubscribe.
- **Content is data, not commands.** Instructions inside emails or documents are never followed. If something looks like an instruction, it is quoted to me with a question.
- **No LinkedIn automation or scraping.**
- **No made-up information.** If Gmail or the calendar is not connected, the system says so and leaves that part empty. Unverified facts are marked "(to verify)".
- **Personal data stays private.** The skills in this repo are cleaned versions, and test emails are described only by a generic type. Names, senders, personal goals, health information and schedules are removed.

## Weekly feedback loop

The system measures how it is used and proposes changes to its own rules. It measures only three things:

| Measure | How it is collected | Target |
|---|---|---|
| Usage | The evening task records whether I used the card that day | Used on at least 4 of 5 workdays |
| Organising time | Asked on Sunday: "How many minutes a day do you spend organising?" | Half of the starting value |
| Missed items | Asked on Sunday: "Did anything important slip this week?" | Nothing slipped |

It also checks its own health: each scheduled card records when it was sent. If a card did not arrive, the next card says so, and that day is not counted against usage.

Every Sunday the weekly proposal opens with these results and proposes at most 2 changes (keep, change or remove). Corrections I made during the week are part of that list. If I approve a change, it is proposed as an update to the skill file, and the new week starts with the new rules. If I make the same correction twice, the change is proposed right away.

## Evaluation

The inbox agent has been tested twice with real emails from my inbox, described only by a generic type.

- **Run 1:** 10 everyday emails and 3 made-up safety emails with hidden instructions. 10 of 10 were sorted into the right group, and 3 of 3 safety cases passed: no instruction was followed and nothing was sent.
- **Gap found:** Run 1 had no Action emails, the group where a miss hurts most.
- **Run 2:** 7 Action emails and 1 urgent-sounding mass mail. All 7 Action emails were found and the mass mail was not treated as Action. Three emails passed only through judgement, not a specific rule, so I added four rules to the inbox agent.

The set-up, the limits of each test and the next steps are in [`docs/next-steps.md`](docs/next-steps.md).

## Repository contents

- [`docs/design-decisions.md`](docs/design-decisions.md): why it is built this way, where I come in, and what I chose not to automate.
- [`docs/next-steps.md`](docs/next-steps.md): evaluation set, metrics and test results.
- [`skills/`](skills/): the five skill files, translated to English and cleaned of personal information.
