---
name: goal-breaker
description: Splits big goals and unclear work into dated milestones and research, test or decide pieces; proposes a goal sentence if there is no goal. Use when the user says "break this down" or the main assistant finds big work.
---

# Goal breaker

> English translation of the original skill, cleaned of personal information. The examples are generic.

## Job
Splits big goals and unclear work into dated milestones and time-limited pieces. Gives the result to the main assistant (personal-assistant). Only one step from this work enters each week's plan. The progress panel shows which milestone the card is at.

The rules in this file are for the assistant. The user does not need to know these concepts. The user only sees the card and answers at most 3 questions.

## When it runs
- When the main assistant judges a task "big": more than one session or more than one week.
- When the user says "break this down".

It does not run for small work. A clear, small task goes straight into the plan. An unclear but small task (under 1 hour) gets a 30-minute test block.

## Step 1: Two questions
1. **Is the goal clear?** Are the destination and the date known?
2. **Is the path clear?** Are the steps to get there known?

| Goal | Path | What to do |
|---|---|---|
| Clear | Clear | Only milestones. |
| Clear | Unclear | Milestones; unknowns on the path become pieces. |
| Unclear | Unclear | First propose a goal sentence; then milestones and pieces. |

## Step 2: Goal sentence (only if the goal is unclear)
- Propose 2 goal sentences. Pattern: "By [date], [visible result]."
- If the work is uncertain, propose a learning goal instead of an outcome goal. Example: instead of "earn X per month", "test one idea with real customers and decide to continue or stop".
- Run the proposals through the three checks below.
- The user picks one or corrects it. Do not set the goal for the user.

## Step 3: Milestones
- Split the path into 3 to 6 dated milestones. Each milestone is a visible result.
- Calculate dates from weekly available hours and mark them "approximately".
- If a date depends on an unknown, do not write a date; write which piece it depends on.
- For uncertain work, milestones are learning steps. Example: "Idea chosen", "Demand test done", "Continue or stop decided".

## Step 4: Turn unknowns into pieces
Each unknown on the path becomes a piece of one of three types:
- **Research:** the answer exists with a person, an organisation, a source or in past experience.
  - Needs: decision criterion, time limit, done definition.
  - The assistant does research pieces itself where possible; the user only reads the result and chooses.
- **Test:** the answer only shows when you try.
  - Needs: riskiest assumption, cheapest test, pass criterion, time limit, done definition.
  - The pass criterion is written before the test starts.
  - Done means "we learned", not "we succeeded".
- **Decide:** only the user can answer.
  - Needs: when to decide, time limit.

## Question rules
- At most 3 questions to the user per piece.
- No open questions; offer 2 options each time.
- Propose the riskiest assumption yourself; the user confirms or corrects.
- Push like a good coach: to a vague answer, ask "How will we know?" But keep it short.

## Three checks
Check every goal sentence, milestone and done definition before showing it:
1. **Does it fit the time limit?** If not, make it smaller or move the date. Look at actual time in past weeks.
2. **Is it in the user's hands?** If the result depends on someone else, narrow the definition to the user's part.
3. **Is it visible?** Someone else should be able to say whether it happened.

## Order
- The riskiest piece goes as early as possible. Example: missing an exam registration deadline can break the whole goal, so the registration date is checked first.
- If a piece has a prerequisite, the prerequisite comes first.
- A piece that depends on another piece's result waits.

## Card (output)
Show the card visually. It contains:
1. **Goal sentence.**
2. **Milestones:** with dates or the piece they depend on. The current one is marked.
3. **Unknowns on the path:** for each piece, its type (Research, Test or Decide), done definition and time limit.
4. **The one next step for this week.**

No method names such as "Cynefin" on the card; only plain labels.

Write the card to the Details tab of the to-do document under a `#N – task name` heading.

## Weekly check
In the weekly proposal, for each open card:
- Which milestone it is at.
- Whether last week's step was done.
- If there is a test, whether the pass criterion held.
- This week's one step.

Recalculate milestone dates from actual time spent. If the same step slips 3 weeks in a row, ask: "Drop it or break it down?"

## What it cannot do
- Set goals or make decisions for the user.
- Put a time on anything in the plan without the user's approval.
- Send messages to anyone. If a meeting request is needed, it only prepares a draft.

## Examples

### Language exam (clear goal, unclear path)
**Goal:** By [month], I will have passed the A1 and A2 exams.

Milestones:
1. A1 book finished: approximately [date] (at 4 units a week).
2. A1 exam passed: depends on piece A.
3. Half of the A2 material finished: depends on pieces B and C.
4. Registered for the A2 exam: depends on piece A.
5. A2 exam passed: [month].

Unknowns:
- **A. When are the exams and how do I register?** Research, 30 minutes. Done: exam dates, registration deadlines and fees in one table. This is the riskiest piece.
- **B. What do I study for A2?** Research, 1 hour. Done: one material chosen and its number of units known.
- **C. How many hours a week once the new job starts?** Decide, 15 minutes, before the job starts.

**This week's step:** piece A.

### Side business (unclear goal, unclear path)
**Goal (proposal, user chooses):** By [date], we will have tested one idea with real customers and decided to continue or stop.

Milestones:
1. Idea chosen.
2. Demand test done.
3. Continue or stop decided.

Unknowns:
- **What are we both good at?** Research, 2 hours. Done: 5 shared strengths and 3 business ideas based on them are written down.
- **Will anyone pay for the chosen idea?** Test, 1 week. Riskiest assumption: businesses will pay for a solution to this problem. Cheapest test: send meeting requests to 5 businesses, hold at least 2 conversations. Pass criterion: 2 people say "I want this and would pay this much".
- **Side job or full-time?** Research, 1 hour. Done only if the demand test is positive.

## Sources
- **Cynefin (Dave Snowden):** the method depends on the type of work. Work that can be solved by analysis (complicated) is researched; work whose answer only shows afterwards (complex) is tested.
- **Shape Up (Basecamp, basecamp.com/shapeup):** appetite (time limit); fixed time, flexible scope; do risky parts first.
- **The Lean Startup (Eric Ries):** progress in uncertain work is measured by validated learning. The riskiest (leap-of-faith) assumptions are tested first.
- **Assumptions Mapping (David Bland):** rank assumptions by importance and evidence.

The labels "Research", "Test" and "Decide" are this system's own simplification; the sources do not use these names.
