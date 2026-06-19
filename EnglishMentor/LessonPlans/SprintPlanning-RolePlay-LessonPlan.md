# Sprint Planning — Task Estimation & Risk Communication — Practice Lesson Plan

**Method**: Produção Escrita (PE) + Role-Play (RP) — Merged  
**Week**: 5 | **Month**: 2 | **Lesson**: 10/24  
**Level**: Intermediate | **Duration**: 55–70 min  
**Text types**: Task estimation messages, risk flags, scope negotiation messages  
**Lesson role**: Aula 2 of the week — Production & Practice (follows the LT vocabulary lesson)

> **Month objective**: The student can actively participate in sprint plannings, retros, and technical discussions, including disagreeing politely and proposing solutions.

---

## Pre-Lesson Note for the Mentor

Students already completed the vocabulary lesson (Aula 1 / Lesson 9) where they learned sprint planning terminology, estimation patterns, and structures. This lesson builds directly on that. Do **not** re-explain concepts from scratch — reference what they observed. Push them to produce immediately.

This is a **1-on-1 lesson**. The student practices writing messages and responses they would use in async sprint planning (Slack/Jira comments) or preparing their estimation reasoning before meetings.

---

## Warm-Up — Patterns from the Vocabulary Lesson (5 min)

**Goal**: Activate prior knowledge before producing. No new content — only recall.

Ask the student (pick 2–3 questions):

1. "What's the difference between a story point and an hour estimate? When would you use each?"
2. "Complete this sentence: 'I'd estimate this at **_ story points because _**'"
3. "If a task is unclear, what question should you ask before estimating?"
4. "What phrase do you use to flag a dependency on another team or task?"
5. "How do you politely push back when scope is unrealistic without sounding negative?"

**Expected recall from the LT lesson:**

- Story points measure **complexity**, not time
- Always give **reasoning** for estimates (dependencies, risks, unknowns)
- Ask for **acceptance criteria** when stories are vague
- Use **"That depends on..."** + specific condition, not just "It depends"
- Phrases: "I'd estimate...", "I see this as medium/high risk", "We're pushing a lot into this sprint"

---

## Section 1 — Anatomy Quick Reference (keep visible during exercises)

Use this as a cheat sheet. Students should not re-read it — just reference it during production.

### Structure of a Task Estimation Comment (Slack/Jira)

```
[Task reference] — I'd estimate this at [X] story points.

[Reasoning]: [Why this complexity? What makes it a 3 vs. a 5?]

[Dependencies/Risks] (if any): [What could block this? What's uncertain?]

[Clarifying questions] (if story is unclear): [What needs to be defined?]
```

**Example:**

```
JIRA-342 (Add Redis caching to product listing API) — I'd estimate this at 5 story points.

This involves setting up the Redis client, implementing cache-aside pattern with TTL,
and adding cache invalidation on product updates. The integration is straightforward,
but we'll need thorough testing to ensure cache consistency.

Risk: If Redis isn't deployed to staging yet, this depends on DevOps (adds 2 days).

Question: Should we cache all product fields or just name/price/image?
```

---

### Phrases for Different Situations

| Situation                       | Phrase template                                                        | Example                                                                                                          |
| ------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Giving estimation**           | `I'd estimate this at [X] story points [because...]`                   | `I'd estimate this at 3 points because it's similar to the auth refactor we did in Sprint 12`                    |
| **Flagging dependency**         | `That depends on [specific condition]`                                 | `That depends on whether the new API endpoints are deployed first`                                               |
| **Flagging risk**               | `I see this as [low/medium/high] risk because...`                      | `I see this as high risk because we've never integrated with this payment provider before`                       |
| **Asking for clarity**          | `What's the acceptance criteria for [specific aspect]?`                | `What's the acceptance criteria for error handling? Do we need retry logic?`                                     |
| **Suggesting breakdown**        | `Can we break this down into [smaller parts]?`                         | `Can we break this down into database migration (3 pts) and API changes (2 pts)?`                                |
| **Pushing back on scope**       | `We're pushing a lot into this sprint. Could we [alternative]?`        | `We're at 28 points already. Could we move the email feature to Sprint 15?`                                      |
| **Declining outside expertise** | `That's outside my wheelhouse. [Person] would have a better estimate.` | `That's outside my wheelhouse. The frontend team would have a better estimate on React performance optimization` |

---

## Section 2 — Scaffolded Writing Tasks (30 min total)

### Writing Task 1 — Basic Task Estimation (7 min)

**Scaffold level**: High (structure provided)

**Context:**
You are a backend developer on a fintech team (Java Spring Boot). Your PM posted a new user story in the sprint planning Slack channel:

**User Story:**

```
JIRA-518: As a user, I want to export my transaction history as a CSV file
so I can import it into my personal finance software.
```

**Technical context you know:**

- Your API already has a `GET /api/transactions` endpoint that returns JSON
- You need to add a new endpoint `GET /api/transactions/export?format=csv`
- CSV generation library (`opencsv`) is already in the project dependencies
- You'll need to handle date formatting, escaping special characters, and file download headers
- You built a similar PDF export feature last month (that was 3 story points)

**Your task**: Write a Slack message estimating this task. Follow the anatomy structure from Section 1.

**Word count target**: 40–70 words.

**Phrase bank for Task 1:**
| Phrase | When to use |
|---|---|
| `I'd estimate this at [X] story points` | Opening your estimation |
| `similar to the [feature] we did in [sprint/month]` | Comparing to previous work |
| `straightforward` / `pretty standard` | Describing low-medium complexity |
| `We already have [library/infrastructure]` | Noting what's already in place |
| `The main work is [specific technical task]` | Explaining where effort goes |

**Write here:**

```

```

---

**Model Answer (read AFTER attempting):**

```
JIRA-518 — I'd estimate this at 2 story points.

The CSV generation is straightforward since we already have the opencsv library
and a similar JSON endpoint. Main work is formatting the data, handling special
characters in transaction descriptions, and setting proper HTTP headers for file
download. Similar complexity to the PDF export we did last month.
```

**Annotations:**

- ✅ Clear estimate with JIRA reference
- ✅ Reasoning mentions what's already done (`already have`) and what needs work (`main work is`)
- ✅ Comparison to previous work (`similar to PDF export`) — shows you're thinking historically
- ✅ Specific technical details without over-explaining
- ✅ No "I think maybe", no excessive hedging

---

### Writing Task 2 — Estimation with Dependency Flag (8 min)

**Scaffold level**: Medium (structure provided, starters available)

**Context:**
You work on a healthcare platform (Node.js/Express + PostgreSQL). Your team is estimating a story for Sprint 14:

**User Story:**

```
JIRA-621: As a doctor, I want to receive real-time notifications when a patient's
vital signs exceed safe thresholds so I can respond immediately.
```

**Technical context:**

- You need to implement WebSocket connections for real-time push
- Your backend has never used WebSockets before — currently all REST
- You'll need to research Socket.IO or native `ws` library
- The vital signs monitoring system is built by another team (Device Integration team)
- Their API is still in beta — you've seen the docs but it's not deployed to staging yet
- You'd need to poll their API every 10 seconds and push to doctors via WebSocket

**Your task**: Write a Slack message estimating this task AND flagging the dependencies/risks. Use the anatomy structure.

**Requirements:**

- Give your story point estimate (1, 2, 3, 5, or 8)
- Explain the complexity
- Flag at least 2 dependencies or risks
- Ask 1 clarifying question if needed

**Word count target**: 60–100 words.

**Phrase bank for Task 2:**
| Phrase | When to use |
|---|---|
| `I'd estimate this at [X] story points, but that depends on...` | Conditional estimation |
| `This is new territory for us` | Flagging unfamiliarity |
| `That depends on whether [condition]` | Flagging external dependency |
| `I see this as [medium/high] risk because...` | Flagging risk explicitly |
| `We'll need to research [technology]` | Acknowledging learning curve |
| `Should we spike this first?` | Suggesting investigation story |
| `Do we need to handle [edge case]?` | Asking for scope clarity |

**Write here:**

```

```

---

**Model Answer (read AFTER attempting):**

```
JIRA-621 — I'd estimate this at 8 story points, but that depends on the Device
Integration API being ready.

This is new territory for us — we've never implemented WebSockets. I'd need to
research Socket.IO vs native ws, handle connection management, and implement polling
of the Device Integration API every 10 seconds. High risk because their API isn't in
staging yet.

Dependencies:
- Device Integration API deployed to staging (currently in beta)
- Decision on WebSocket library (Socket.IO vs ws)

Question: Do we need to handle offline doctors (message queuing) or just real-time?

Alternative: Could we spike WebSocket research separately (2 pts) before estimating
the full feature?
```

**Annotations:**

- ✅ Estimate with explicit condition (`but that depends on`)
- ✅ Flags unfamiliarity (`new territory`) without sounding incompetent
- ✅ Lists specific dependencies as bullet points — easy to scan
- ✅ Asks clarifying question about scope (offline handling)
- ✅ Proposes alternative (spike story) — shows strategic thinking
- ✅ Technical details without jargon overload

---

### Writing Task 3 — Pushing Back on Scope Creep (17 min)

**Scaffold level**: Low (situation only — produce independently)

**Context:**
You are on the backend team of a B2B logistics platform (Spring Boot + PostgreSQL). It's Monday morning sprint planning via Slack. The team has already committed to 26 story points (your typical velocity is 25–28).

**Current sprint backlog:**

- Authentication module refactor (8 pts) — you're assigned
- CSV export for shipment reports (3 pts) — you're assigned
- Database index optimization (5 pts) — teammate assigned
- Bug: incorrect timezone handling in API responses (3 pts) — teammate assigned
- Documentation: API endpoint reference (2 pts) — teammate assigned
- Testing: integration tests for new payment flow (5 pts) — teammate assigned

**Total: 26 points**

**New message from PM in #sprint-planning:**

```
@team Quick heads up — Sales just closed a big client (AcmeCorp) and they need
one more thing for the demo next Friday: bulk shipment upload via CSV. Basically
the reverse of the CSV export. Should be quick since we already have the CSV
library, right? Can we squeeze this into Sprint 14?
```

**Your assessment:**

- Bulk upload is NOT quick — it needs:
  - File upload handling (multipart/form-data)
  - CSV parsing with validation (duplicate tracking numbers, invalid addresses, missing required fields)
  - Batch database inserts with transaction handling
  - Error reporting (which rows failed and why)
  - Rate limiting (what if someone uploads 100k rows?)
- This is realistically **5 story points**, not 1–2
- Adding this would put the team at **31 points** — 20% over velocity
- Your auth refactor is critical tech debt — can't be delayed
- The integration tests (5 pts) could potentially be moved to Sprint 15

**Your task**: Write a Slack reply to the PM. You need to:

1. Acknowledge the business need (don't sound dismissive)
2. Give a realistic estimate for bulk upload
3. Explain why it's not "quick"
4. Propose an alternative (move something else, or push bulk upload to Sprint 15)
5. Keep the tone collaborative, not defensive

**Requirements:**

- Professional, collaborative tone
- No "I think maybe" hedging
- Clear reasoning with specific technical points
- Propose at least one concrete alternative

**Word count target**: 80–120 words.

**Write here:**

```

```

---

**Model Answer (read AFTER attempting):**

```
@PM Totally understand the AcmeCorp demo is critical. But bulk CSV upload is more
complex than it looks — I'd estimate it at 5 story points, not 1-2.

Why it's not quick:
- Needs file upload handling, row-by-row validation, batch inserts with transactions
- Error reporting (which rows failed, why)
- Edge cases: duplicates, malformed CSVs, rate limiting for large files

That would put us at 31 points (we're at 26, velocity is 25-28).

Alternative: Could we move the integration testing story (5 pts) to Sprint 15? That
would free up capacity for bulk upload while keeping the auth refactor on track.

Or we build a lightweight version now (manual DB insert tool for Sales to use for
the demo) and do the full CSV upload in Sprint 15. Thoughts?
```

**Annotations:**

- ✅ Opens with empathy (`totally understand`, `critical`) — not dismissive
- ✅ Clear estimate with reasoning (`I'd estimate... not 1-2`)
- ✅ Bullet list of technical complexity — easy to scan
- ✅ Mentions velocity data (`we're at 26, velocity is 25-28`) — data-driven
- ✅ Proposes TWO alternatives (move testing story, or lightweight version now) — collaborative problem-solving
- ✅ Ends with `Thoughts?` — invites discussion, not a hard no
- ✅ No "I think", no excessive hedging, but still polite
- ✅ Explains technical complexity without talking down to PM

---

## Section 3 — Error Clinic (15 min)

### The 10 Most Common Errors Brazilian Devs Make in Sprint Planning Communication

Work through each error. For each one: read the wrong version, identify what's wrong before reading the explanation, then study the corrected version.

---

**Error 1 — Giving estimates without reasoning**

❌ Wrong:

```
JIRA-432 — 5 story points
```

Identified problems:

- No reasoning — team doesn't know why it's a 5
- Forces others to ask "Why 5?" in follow-up messages
- Looks like you're guessing

✅ Corrected:

```
JIRA-432 — I'd estimate this at 5 story points because it involves database schema
migration, updating 3 API endpoints, and backfilling existing records. Similar scope
to the user preferences migration in Sprint 11.
```

📖 **Why + Memorable Rule:**
An estimate without reasoning is just a number. Your team needs to understand your thought process to calibrate their own estimates and catch gaps you might have missed.

> **Rule**: Every estimate needs a "because" — compare to past work, list the main tasks, or flag what's uncertain.

---

**Error 2 — Using "I think" as a filler word excessively**

❌ Wrong:

```
I think... maybe... this could be like... I think 3 points? I'm not sure, but
I think it's probably not that hard, so yeah, I think 3.
```

Identified problems:

- "I think" appears 4 times — sounds insecure
- "maybe", "not sure", "probably" — excessive hedging
- Team won't trust your estimate

✅ Corrected:

```
I'd estimate this at 3 story points based on the similar API refactor we did last
sprint. Caveat: if the frontend needs changes too, add another 2 points.
```

📖 **Why + Memorable Rule:**
"I think" in Portuguese (eu acho) is conversational filler. In English professional contexts, excessive use signals uncertainty. Use it once if you're genuinely uncertain, but follow with reasoning.

> **Rule**: Replace "I think" with "I'd estimate" (for estimates) or "Based on X" (for reasoning).

---

**Error 3 — Not asking for clarification when a story is vague**

❌ Wrong:

```
JIRA-501 — 5 points

[Student internally: "I have no idea what 'improve the dashboard' means, but
I don't want to look dumb by asking"]
```

Identified problems:

- Accepting a vague story without pushback
- Your 5-point estimate might be way off because you're guessing scope
- Later: story balloons to 10 points mid-sprint → team velocity crashes

✅ Corrected:

```
JIRA-501 — I need clarification before estimating. "Improve the dashboard" is
pretty vague. Are we talking about:
- Performance (faster load time)?
- UX changes (new layout)?
- New features (add filters)?

Could you add acceptance criteria to the ticket? Happy to estimate once scope is clear.
```

📖 **Why + Memorable Rule:**
Asking questions doesn't make you look junior — it makes you look careful. Senior developers ask the most questions because they've been burned by vague stories before.

> **Rule**: If you can think of 2+ different interpretations of a story, it's too vague. Ask before estimating.

---

**Error 4 — Saying "It depends" without explaining what it depends on**

❌ Wrong:

```
PM: How long for the payment integration?
Dev: It depends.
PM: ...on what?
Dev: [awkward silence]
```

Identified problems:

- In Portuguese, "depende" can stand alone as a complete answer
- In English, you must specify the condition
- Leaving it hanging forces a follow-up question

✅ Corrected:

```
PM: How long for the payment integration?
Dev: That depends on whether we're using Stripe or building a custom integration.
Stripe would be 3 story points. Custom would be 8+ because we'd need to handle
PCI compliance ourselves.
```

📖 **Why + Memorable Rule:**
"It depends" is the start of a sentence in English, not the end.

> **Rule**: Always complete the sentence: "That depends on [specific condition]. If X, then Y. If Z, then W."

---

**Error 5 — Over-committing to avoid disappointing the PM**

❌ Wrong:

```
PM: Can you finish the auth refactor AND the CSV export this sprint?
Dev: [knows it's unrealistic but says] Yeah, I'll make it work. I'll figure it out.
```

Identified problems:

- Brazilian cultural tendency to avoid saying "no" to authority
- Sets unrealistic expectations
- When you can't deliver, trust is damaged more than if you'd pushed back early

✅ Corrected:

```
PM: Can you finish the auth refactor AND the CSV export this sprint?
Dev: The auth refactor alone is 8 points, which is most of my capacity. I could
do a lightweight version of CSV export (2 pts) OR we could move the full export
to Sprint 15. Which is higher priority?
```

📖 **Why + Memorable Rule:**
In international tech teams, saying "no, but here's what I CAN do" is seen as professional and strategic, not negative.

> **Rule**: Never commit to unrealistic scope to avoid conflict. Propose alternatives instead: "I can do X, OR we could move Y. What's the priority?"

---

**Error 6 — Using false cognate "pretend" when you mean "intend/plan"**

❌ Wrong:

```
I pretend to finish this by Wednesday.
```

(_In Portuguese: "pretendo fazer" = plan to do. In English: "pretend" = fingir._)

Identified problems:

- "Pretend" in English means fake/insincere
- Saying "I pretend to finish" sounds like you're lying
- Common false cognate mistake

✅ Corrected:

```
I plan to finish this by Wednesday.
OR: I'm aiming to finish this by Wednesday.
OR: I should have this done by Wednesday.
```

📖 **Why + Memorable Rule:**
`Pretendo` → `plan`, `intend`, `aim to`. Never `pretend`.

> **Rule**: "I pretend" only works if you're talking about Halloween costumes. Use "I plan" for actual work.

---

**Error 7 — Estimating work outside your area of expertise**

❌ Wrong:

```
PM: How long for the React form redesign?
Backend Dev: Probably 2 story points?
[Later: Frontend dev says it's actually 8 points because of accessibility requirements]
```

Identified problems:

- Giving estimates for work you don't understand well
- Your estimate is meaningless and causes planning errors
- Frontend/ops/QA have better context

✅ Corrected:

```
PM: How long for the React form redesign?
Backend Dev: That's outside my wheelhouse. Priya (frontend lead) would have a
much better estimate — she built the last form redesign in Sprint 10.
```

📖 **Why + Memorable Rule:**
Admitting you're not the right person to estimate is a sign of maturity, not weakness.

> **Rule**: If you haven't done that type of work before, say "That's outside my wheelhouse" and redirect to the expert.

---

**Error 8 — Not flagging risks because you don't want to sound negative**

❌ Wrong:

```
JIRA-617 (integrate with new payment provider) — 5 story points. Should be fine.
```

[Student internally: "We've never used this provider, the docs look incomplete,
and there's no sandbox... but I don't want to sound like I'm complaining"]

Identified problems:

- Hidden risks explode mid-sprint
- Team commits to unrealistic timelines
- You look bad when the story takes 12 points instead of 5

✅ Corrected:

```
JIRA-617 — I'd estimate this at 5 story points IF the provider has a working
sandbox environment. High risk: their documentation is sparse and we've never
used this provider before. Should we spike this first (2 pts investigation)
before committing to the full integration?
```

📖 **Why + Memorable Rule:**
Flagging risks early is a senior developer behavior. It's not pessimism — it's risk management.

> **Rule**: If you can think of 2+ ways this task could go wrong, say "I see this as medium/high risk because [specific reason]."

---

**Error 9 — Starting estimates with "É difícil" (literal translation: "It's difficult")**

❌ Wrong:

```
It's difficult. Maybe 5 points.
```

(_Direct translation of "É difícil estimar" or "É difícil dizer"_)

Identified problems:

- Sounds like you're complaining or being evasive
- "It's difficult" doesn't communicate anything actionable
- Frames the conversation negatively

✅ Corrected:

```
I'd estimate this at 5 story points, but I'd need to see the acceptance criteria
first — there are a few unknowns around error handling.
```

OR:

```
Hard to say without more context. Could be 3 points if we reuse the existing
auth flow, or 8 if we need custom logic. Can you clarify the requirements?
```

📖 **Why + Memorable Rule:**
Instead of saying "it's difficult" (which focuses on the problem), say what you need to make it clearer (which focuses on the solution).

> **Rule**: Ban "it's difficult" from your vocabulary. Replace with: "I'd need [X] to estimate accurately" or "That depends on [Y]."

---

**Error 10 — Writing overly formal, stiff language in Slack**

❌ Wrong:

```
In accordance with the aforementioned technical specifications, I hereby estimate
the complexity of the aforementioned task to be approximately five story points,
contingent upon the availability of the requisite infrastructure.
```

Identified problems:

- Reads like a legal contract, not a team chat
- "Aforementioned", "hereby", "requisite" — way too formal
- Sounds like machine translation from formal Portuguese

✅ Corrected:

```
I'd estimate this at 5 story points, assuming the Redis infrastructure is already
set up. If not, add 2 days for DevOps to deploy it.
```

📖 **Why + Memorable Rule:**
Slack/Jira communication is professional but conversational. Write like you're talking to a colleague in a video call, not submitting a legal document.

> **Rule**: If your Portuguese teacher would approve of how formal it sounds, it's too formal for Slack. Relax the language.

---

### Mini-Drill — Fix These 5 Sentences (5 min)

Correct each sentence in place. Write your corrected version below each one.

**1.**

```
❌  I think... maybe... this could be like 3 points? I'm not really sure.
✅  Your correction: ___________________________________
```

**2.**

```
❌  It depends. [stops talking]
✅  Your correction: ___________________________________
```

**3.**

```
❌  I pretend to have this ready by Thursday.
✅  Your correction: ___________________________________
```

**4.**

```
❌  PM asks about React work. Backend dev: "Probably 5 points."
✅  Your correction: ___________________________________
```

**5.**

```
❌  JIRA-888 — 8 story points [no reasoning provided]
✅  Your correction: ___________________________________
```

---

**Mini-Drill Answer Key:**

1. `I'd estimate this at 3 story points based on the similar API migration we did last month.`  
   _(Remove hedging; add reasoning and comparison)_

2. `That depends on whether the external API is already deployed to staging. If yes, 3 points. If not, add 2 days for DevOps setup.`  
   _(Complete the sentence with specific conditions)_

3. `I plan to have this ready by Thursday.` OR `I'm aiming to finish this by Thursday.`  
   _(`Pretendo` → `plan`, not `pretend`)_

4. `That's outside my wheelhouse — Priya (frontend lead) would have a better estimate for React performance work.`  
   _(Redirect to the expert, don't guess)_

5. `JIRA-888 — I'd estimate this at 8 story points because it involves database migration, API refactor, and backfilling 2M records. High complexity similar to the user merge we did in Sprint 9.`  
   _(Add reasoning, comparison, and technical breakdown)_

---

## Section 4 — Speed Round (5 min)

### 5 Estimation Messages in Under 5 Minutes

Set a timer. Write one Slack message per scenario. Include estimate + brief reasoning. No overthinking.

**Scenario 1:**  
`JIRA-234: Add pagination to GET /api/users endpoint` — currently returns all users (slow). You need to add `page` and `limit` query params. You did this for `/api/products` last month (that was 2 story points).

```
Your message: ___________________________________
```

**Scenario 2:**  
`JIRA-445: Migrate user passwords from bcrypt to Argon2` — requires updating the auth library, rehashing passwords on next login, and handling rollback if something breaks. This is sensitive security work. You estimate 5 points, but you're flagging it as high risk.

```
Your message: ___________________________________
```

**Scenario 3:**  
`JIRA-556: Add logging for all failed API requests` — straightforward if you use the existing logging middleware. Estimate 1 story point.

```
Your message: ___________________________________
```

**Scenario 4:**  
`JIRA-667: Integrate with new CRM system API` — the CRM team hasn't given you API docs yet. You can't estimate without knowing the integration complexity.

```
Your message: ___________________________________
```

**Scenario 5:**  
`JIRA-778: Optimize database queries for the analytics dashboard` — the PM says "just make it faster". No profiling done yet. You need to investigate first.

```
Your message: ___________________________________
```

---

**Speed Round Reference Answers:**

| #   | Strong example                                                                                                                                                                                                                 |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | `JIRA-234 — 2 story points. Same work as the /api/products pagination last month. Add page/limit params, update the repository query, and test with large datasets.`                                                           |
| 2   | `JIRA-445 — 5 story points. High risk: password migration is sensitive. Involves library upgrade, incremental rehashing on login, and rollback plan. Should we spike the rollback strategy first?`                             |
| 3   | `JIRA-556 — 1 story point. Straightforward — we already have logging middleware. Just add a filter for status >= 400.`                                                                                                         |
| 4   | `JIRA-667 — Can't estimate yet. That depends on getting the CRM API documentation. Once we see the auth flow and endpoints, I can provide a realistic estimate. Can someone ping the CRM team?`                                |
| 5   | `JIRA-778 — "Make it faster" is too vague. Can we break this into: (1) Investigate bottleneck (2 pts spike), then (2) Implement fix based on findings? Might be N+1 queries or missing indexes — won't know until we profile.` |

**Self-check:**

- Did you provide reasoning for all estimates? ✓/✗
- Did you flag risks/dependencies where relevant? ✓/✗
- Did you ask for clarification when stories were vague? ✓/✗
- No excessive hedging ("I think maybe")? ✓/✗

---

## Section 5 — Self-Evaluation Checklist

Use this to score your **Writing Task 3** (the scope pushback message). Be honest.

```
Before submitting, verify:

TONE & PROFESSIONALISM
[ ] 1. The message acknowledges the business need (not dismissive)
[ ] 2. The tone is collaborative, not defensive or negative
[ ] 3. No excessive hedging ("I think maybe") but still polite

CONTENT — ESTIMATION
[ ] 4. Clear estimate provided with specific story points
[ ] 5. Reasoning explains WHY it's not "quick" with technical details

CONTENT — ALTERNATIVES
[ ] 6. At least one concrete alternative proposed (move story, lightweight version, etc.)
[ ] 7. Mentions team velocity or capacity to support the pushback with data

CLARITY
[ ] 8. Technical complexity listed as bullets or clear structure (easy to scan)
[ ] 9. Ends with invitation for discussion ("Thoughts?", "What's the priority?")

LANGUAGE
[ ] 10. No false cognates, no overly formal language, no Portuguese phrases
```

**Scoring:**

- 9–10 ✅: Excellent. You're ready to negotiate scope in international teams.
- 7–8 ✅: Good foundation. Review the items you missed and rewrite those sections.
- 5–6 ⚠️: Revisit Section 3 (Error Clinic) and rewrite with emphasis on alternatives and tone.
- < 5 🔁: Book extra practice time. Work through Error Clinic again with the mentor.

---

## Section 6 — Error Patterns Specific to Brazilian Devs

A focused summary of the patterns to internalize — revisit monthly.

| Pattern              | Trigger word/phrase                      | Replace with                                     |
| -------------------- | ---------------------------------------- | ------------------------------------------------ |
| False cognate        | `pretend` (meaning pretendo)             | `plan`, `intend`, `aim to`                       |
| False cognate        | `realize` (meaning realizar)             | `implement`, `build`, `complete`                 |
| False cognate        | `actually` (meaning atualmente)          | `currently`, `at the moment`                     |
| Excessive hedging    | `I think maybe probably not sure`        | `I'd estimate`, `Based on X`, `In my experience` |
| Incomplete condition | `"It depends"` [stops talking]           | `"That depends on [X]. If Y, then Z."`           |
| Over-formality       | `aforementioned`, `hereby`, `requisite`  | Drop entirely — use plain English                |
| No reasoning         | `5 story points` [no explanation]        | `5 points because [technical breakdown]`         |
| Silent acceptance    | Accepting vague stories without pushback | `What's the acceptance criteria for [X]?`        |
| Over-commitment      | `Yeah, I'll make it work` (unrealistic)  | `I can do X OR we move Y. What's the priority?`  |
| Avoiding risk flags  | Not mentioning known risks               | `I see this as high risk because [reason]`       |

---

## Section 7 — Homework

Due before **Lesson 11 (Aula 1, Week 6)**.

---

### Task 1 — Estimate 3 Real Tasks from Your Current Project

Pick 3 tasks from your actual backlog (or realistic fictional tasks) and write estimation messages for each in English.

**Requirements for each:**

- Story point estimate (1, 2, 3, 5, 8)
- Technical reasoning (why that complexity?)
- Flag dependencies or risks (if any)
- Ask clarifying questions (if story is vague)
- 50–80 words per message

**Task types to cover:**

1. One straightforward task (low complexity)
2. One task with dependencies or unknowns (medium-high complexity)
3. One vague task where you need to ask for clarification before estimating

---

### Task 2 — Practice Pushing Back on Scope

Write a response to this scenario:

**Context:**  
Your team is at 27 story points (velocity is 25-28). Your PM posts in Slack:

```
"Hey team, CEO just asked if we can add two-factor authentication to Sprint 14.
Marketing is pitching this to enterprise clients next week. I know we're packed,
but it's really important. Can we make it happen?"
```

**Your task:**  
Write a Slack reply that:

- Acknowledges the business need
- Gives a realistic estimate for 2FA (it's at least 5-8 story points: SMS codes, TOTP setup, backup codes, testing)
- Proposes alternatives (move something, do lightweight version, push to Sprint 15)
- Maintains collaborative tone

**Word count**: 80–120 words

---

### Task 3 — Record Yourself Explaining an Estimate (Audio)

Pick one complex task from your project and record yourself (voice memo on phone, 1-2 minutes) explaining:

1. Your story point estimate
2. Why that complexity (dependencies, risks, unknowns)
3. What could make it take longer

**Goal:** Practice speaking your estimation reasoning out loud, not just writing it. Use phrases from Section 1.

---

## Section 8 — Mentor's Live Practice Card

> **How to use this section**: Give the student the "Sprint Planning Scenario" below. Give them 20–25 minutes to write all 4 messages independently. Debrief using the Self-Evaluation Checklist (Section 5).

---

### Sprint Planning Scenario — E-commerce Platform Overhaul

**Context:**  
You are a backend developer on an e-commerce platform team (Node.js/Express + MongoDB). Your team is planning Sprint 16. Current velocity: 24-26 story points per sprint. It's async sprint planning via Slack #sprint-planning channel.

**Messages from your PM (posted Monday 9 AM):**

```
@team Sprint 16 planning time! Here's the backlog for this sprint:

1. JIRA-801: Add wishlist feature (users can save products for later)
2. JIRA-802: Implement product recommendation engine using ML
3. JIRA-803: Fix: checkout fails when user has 50+ items in cart
4. JIRA-804: Add admin analytics dashboard
5. JIRA-805: Migrate session storage from memory to Redis
6. JIRA-806: Improve search performance

Please estimate and flag any blockers. We need wishlist for the marketing campaign
launching in 2 weeks!
```

---

**Your task:** Write 4 Slack messages:

**Message 1:** Estimate JIRA-801 (wishlist feature)

- You need to add a `wishlists` collection in MongoDB
- API endpoints: `POST /api/wishlist/items`, `GET /api/wishlist`, `DELETE /api/wishlist/items/:id`
- Frontend team already built the UI (that was 3 points)
- You did a similar "favorites" feature last quarter (that was 3 backend points)

**Message 2:** Flag concerns about JIRA-802 (ML recommendation engine)

- This is way out of scope for a normal sprint
- You've never built ML features before
- Would need research on libraries (TensorFlow.js vs external API like AWS Personalize)
- Depends on having user behavior data (do you even track clicks/purchases?)
- You estimate this as 13+ story points (too big for one sprint)
- Suggest breaking it down or spiking it first

**Message 3:** Estimate JIRA-805 (Redis migration) with dependency

- You estimate 5 story points
- Straightforward migration using `connect-redis`
- BUT depends on DevOps deploying Redis to staging first (you'll check with them)
- Medium risk: need to test session persistence carefully
- Ask if there's a rollback plan

**Message 4:** Push back on total scope

- After seeing all 6 stories, you realize the team is overcommitting
- Your rough estimates: 801 (3), 802 (13+), 803 (2), 804 (8), 805 (5), 806 (unclear) = 31+ points
- Team velocity is 24-26
- Propose moving ML recommendation (802) to next sprint
- Suggest spiking search performance (806) investigation first (2 pts) before committing to full optimization

---

**Write your 4 messages here:**

```
Message 1 (Wishlist estimation):


Message 2 (ML recommendation concerns):


Message 3 (Redis migration with dependency):


Message 4 (Scope pushback):

```

---

### Reference Answers _(for mentor use only — do not share before student attempts)_

**Message 1:**

```
JIRA-801 (Wishlist) — I'd estimate this at 3 story points.

Similar scope to the favorites feature we built in Q2. Need to add a wishlists
collection in MongoDB and 3 endpoints (POST, GET, DELETE). Frontend UI is already
done (nice!). Main work is schema design, business logic for duplicate prevention,
and integration tests.
```

**Message 2:**

```
JIRA-802 (ML recommendation engine) — I see this as 13+ story points. Way too big
for one sprint.

This is new territory for the team. We'd need to:
- Research ML approach (TensorFlow.js? AWS Personalize?)
- Set up user behavior tracking (do we even collect this data?)
- Train/tune the model
- Integrate with product catalog
- Test accuracy

High risk. Can we break this into:
1. Spike: Research recommendation approaches (3 pts) — Sprint 16
2. MVP implementation (8 pts) — Sprint 17
3. Tuning and optimization (5 pts) — Sprint 18

That lets us validate the approach before committing to full build.
```

**Message 3:**

```
JIRA-805 (Redis session migration) — I'd estimate this at 5 story points.

Straightforward migration using connect-redis. Main work is:
- Set up Redis client config
- Update session middleware
- Test session persistence across server restarts
- Load testing to verify performance

Dependency: DevOps needs to deploy Redis to staging first. I'll check with them today.

Question: Do we have a rollback plan if the migration causes issues in production?
(e.g., keeping old session handler as fallback for 1 sprint)
```

**Message 4:**

```
@PM Looking at the full backlog, I think we're overcommitting. Quick estimates:
- 801 (Wishlist): 3 pts
- 802 (ML recommendations): 13+ pts
- 803 (Cart bug): 2 pts
- 804 (Analytics dashboard): 8 pts (estimate from @teammate)
- 805 (Redis migration): 5 pts
- 806 (Search performance): Can't estimate without investigation

That's 31+ story points. Our velocity is 24-26.

Proposal: Move ML recommendations (802) to Sprint 17 and spike it first. Keep
wishlist (critical for marketing), Redis migration (tech debt), and cart bug
(customer blocker).

For search performance (806), can we do a 2-point investigation spike this sprint,
then estimate the fix for Sprint 17 once we know the bottleneck?

That keeps us at ~25 points: 801 (3) + 803 (2) + 804 (8) + 805 (5) + 806 spike (2)
+ buffer (5) = 25. Thoughts?
```

**Debrief checklist for mentor:**

- Did the student provide reasoning for all estimates?
- Did they flag risks and dependencies clearly?
- Was the scope pushback collaborative, not defensive?
- Did they propose concrete alternatives with data (velocity, story point totals)?
- No excessive hedging or false cognates?

---

**End of Lesson Plan**
