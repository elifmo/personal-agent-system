# Design decisions

## 1. Skills instead of code

Every agent is a Claude skill: a written set of instructions with roles, rules and limits. There is no custom code.

- Rules are in plain language, so I can read, check and change them myself.
- A rule change is an edit to one file, which fits the weekly feedback loop.
- The connectors (Gmail, Google Calendar) and documents already exist in Claude. I did not need to build integrations.

## 2. One main assistant and three specialist skills

The main assistant is the only one that talks to me. The specialist skills give their output to the main assistant, not to me.

- **One entry point.** I get one card with one plan, not messages from several agents.
- **One job per skill.** The inbox agent sorts and drafts. The goal breaker splits work. Application writing writes. Each one is short enough to check.
- **Separate limits per skill.** Each skill has its own "cannot do" list. The inbox agent, which touches external content, has the strictest limits.
- **Reuse.** The application-writing rules are also used by the inbox agent when a draft is about a job application.

## 3. Where I come in

| Step | Who does it |
|---|---|
| Reading mail and calendar, sorting, drafting | System |
| Proposing a plan, time limits and "done" definitions | System |
| Approving the plan or changing it | Me |
| Putting a time on a task or adding it to the calendar | System, only after my approval |
| Sending any email or message | Me |
| Setting a goal or making a decision | Me. The system proposes two options. |
| Approving a rule change | Me |

The system comes with proposals, not open questions. Questions always have two options, and the goal breaker asks at most 3 questions per piece.

## 4. Reminders come where I already look

Reminders are only in the evening card and the weekly proposal. There are no other notifications.

- At most 3 reminders, each with a smallest next step of 15 to 30 minutes.
- The evening card should take one minute to read and need at most 3 taps.
- Time is made visible: progress bars, countdowns and plans with times.

## 5. The method depends on the type of work

Each new task gets two questions: is it clear what to do? If not, does the answer exist somewhere?

- Clear: put it in the plan.
- Answer exists somewhere: Research.
- Answer only shows when you try: Test, with a pass criterion written before the test starts. "Done" means "we learned", not "we succeeded".
- Only I can answer: Decide.

This is based on Cynefin (Dave Snowden), Shape Up (Basecamp), The Lean Startup (Eric Ries) and Assumptions Mapping (David Bland). The labels Research, Test and Decide are my own simplification.

## 6. Three checks before anything is shown

Every goal, milestone and "done" definition is checked before it reaches me:
1. **Does it fit the time limit?** If not, make it smaller. Look at actual time spent in past weeks.
2. **Is it in my hands?** If the result depends on someone else, the definition covers only my part. Example: "asked for a meeting", not "had the meeting".
3. **Is it visible?** Someone else should be able to say whether it is done.

## 7. What I chose not to automate

| Not automated | Why |
|---|---|
| Sending emails and messages | A wrong email cannot be taken back. The cost of one approval click is small. |
| Applying for jobs | Each application goes out under my name. |
| Deleting, archiving or marking mail as read | I want the inbox to stay as I left it, so I can trust it. |
| Clicking links in emails, unsubscribing | Risk of phishing and prompt injection. |
| Payments and purchases | Money moves only with my action. |
| LinkedIn | No automation or scraping. Job alert emails are used as input instead. |
| Setting goals and making decisions | The system proposes; I choose. |
| Changing its own rules | It proposes a skill update; it changes only after I approve. |
