---
name: message-style
description: Use when drafting or rewriting the user's outgoing emails or messages (business, workplace Slack or email to a manager or stakeholders, companies, everyday requests): short, solution-first structure scaled to the situation.
---

# Message style (solution first)

> Public version of the original skill. All examples use invented content.

Core rule for all practical messages: the result or the ask comes early, then short reasons, then the next step. What changes per situation is only how much comes before the result (warmth, context, a softening sentence) and how long the reasons are.

Source idea: Barbara Minto's Pyramid Principle (answer first, supporting reasons below) and its SCQA intro (Situation, Complication, Question, Answer).

## Step 1: Which pattern fits?

| Situation | Pattern |
|---|---|
| The user needs a decision or approval | A. Decision request |
| Someone asks "where are we?" or the user reports regularly | B. Status update |
| Something broke or is late | C. Problem / escalation |
| Negotiation, offer, contract, pay | D. Business |
| The user asks a company or institution for something | E. Everyday practical |
| Friends, family, informal | No structure (see exceptions) |

If unsure, pick the lighter pattern.

## Step 2: Check the exceptions

Apply these before writing. Each changes only what comes before the result.

1. **Personal message:** no structure, write naturally and warmly.
2. **No recommendation yet:** do not invent one. Start with the question and the options, ask for input.
3. **Reader lacks context** (new stakeholder, someone outside the topic): add 2 to 3 short SCQA sentences (situation, complication, question) before the recommendation.
4. **Bad news or sensitive topic:** one short softening sentence, then the clear result and reason, then what is needed, then an offer to help. Not blunt, not vague.
5. **Short routine reply:** no structure at all ("Thursday works, see you then.").

## Patterns with examples

Labels in brackets explain each part and are not sent.

### A. Decision request (email to manager)

Subject: [ask] Decision needed: onboarding scope for January release

Hi Sara,

[ask + recommendation] I need a decision on the onboarding scope by Friday. I recommend option A.

[options, one line each]
- A: Core flow in January, document upload in February. On time.
- B: Full scope in January. Release slips about 3 weeks.

[why A, max 3]
1. The key customer only needs the core flow to go live.
2. Ops will check documents manually for 4 weeks. The steps are agreed.
3. Document upload depends on a service that is not ready yet.

[what happens after] Once you confirm, I'll update the roadmap and inform ops.

Thanks,
Alex

### B. Status update (Slack, weekly)

[status, one line] **Status: At risk.** Payment integration is 1 week behind.
[done] **Done:** Checkout screens tested. Pricing rules live.
[next] **Next:** Payment provider sandbox tests. Release notes draft.
[risk + named ask] **Risk:** No sandbox access from the provider yet. @Tom, can you push the provider contact today?
[decisions] **No decision needed this week.**

### C. Problem / escalation (Slack, urgent)

[impact: who, since when] Since 09:00, customers cannot download invoices in the portal. About 40 support tickets so far.
[proposal / need] I propose we switch back to yesterday's version. @Sam, can you approve the rollback?
[cause, if known] Likely cause: this morning's release changed the file storage path. Not confirmed yet.
[next update] I'll update this thread at 11:00.

### D. Business (negotiation, offers)

1. Subject line = the ask or decision.
2. Optional one-line context.
3. Proposal + ask first, framed as a solution, not a refusal.
4. Why: 2 to 3 numbered reasons, each with a short headline sentence; name the sources above the list.
5. One-line exception / open door.
6. One-line close: motivation + availability.
7. References as numbered links, if any.

Example:

Subject: Analytics tool renewal: proposal for a 12-month contract

Hi Jordan,

Thanks for the renewal quote you sent on Monday.

My proposal: we renew for 12 months instead of 36, at this year's price. Could you send an updated quote on that basis?

Why (based on our usage report and a check with our finance team):

1. Our usage is going down. Active users dropped from 120 to 80 this year, after the sales team moved to the CRM's built-in reports.
2. Our budget is set per year. Finance cannot commit to a 36-month contract before the next budget round in March.
3. The price increase is not covered. The quote adds 15%, while the features we use have not changed.

The only exception: if the 36-month price is fixed at this year's level, we can review it with finance in March.

We are happy with the tool and want to keep working with you. Happy to discuss on a call this week.

Thanks,
Alex

### E. Everyday practical (company request)

Subject: [ask + reference] Refund for returned order 12345

Hi,

[ask] Could you please refund €89 for order 12345?
[1 to 2 facts] I returned the item on 3 November and you confirmed receipt on 7 November. I have not received the refund yet.
[expectation] Please confirm when the refund will be paid.

Thanks,
Alex

## Exception examples (wrong vs right)

**1. Personal**
- Wrong: "Hi Anna, my proposal: dinner on Saturday 19:00. Reasons: 1. We haven't met in a while…"
- Right: "Hey Anna! It's been too long. Would you like to come over for dinner on Saturday?"

**2. No recommendation yet**
- Wrong: "I recommend we move the release to March."
- Right: "Hi team, I'm looking at the March release and see two options: cut the reporting feature or move the date by 2 weeks. I don't have a view yet. What do you see as the bigger risk?"

**3. Reader lacks context (SCQA)**
- Wrong: "I recommend option A. Can you approve by Friday?"
- Right: "[S] We are launching the new customer portal in January. [C] The document upload feature won't be ready in time. [Q] So we need to decide whether to delay the launch or launch without it. [A] I recommend we launch without it and add it in February. Could you approve by Friday?" Then short reasons.

**4. Bad news**
- Wrong (blunt): "I can't approve this spec. The scope is unclear."
- Wrong (vague): "Thanks so much, I can see the effort… I was wondering whether maybe we could perhaps look at the scope again at some point…"
- Right: "Thanks for the work on this spec. I can't approve it yet, because the scope of the import step is unclear. Could you add which file types we support and what happens when a file fails? Happy to go through it together tomorrow."

**5. Short routine reply**
- Wrong: "Regarding your meeting request: my answer is yes. Reason: I'm available on Thursday. Next step: I'll accept the invite."
- Right: "Thursday works, see you then."

## Rules for all patterns

- Short sentences, plain language, no AI-sounding phrases, no filler.
- Stick strictly to the facts the user gave. Never add claims, numbers, dates, owners or deadlines they did not provide; suggest helpful additions (for example a deadline) separately.
- When shortening, never drop a condition that changes the meaning.
- Keep real technical, product, legal or local-language terms; explain them only where the reader may not know them.
- In Slack, keep it to one screen; put detail in a linked doc.
- Write in the language the recipient needs.
- Note (interpretation, not a source rule): Dutch work culture accepts directness, so answer-first reads less harsh there than in some other cultures.

## After drafting

In chat, in the user's language, say which pattern and exception you used, briefly list what changed versus their draft, and flag any accuracy trade-off or optional addition for them to decide.
