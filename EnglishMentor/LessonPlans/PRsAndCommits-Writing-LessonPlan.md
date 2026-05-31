# Writing PR Descriptions & Commit Messages — Practice Lesson Plan
**Method**: Produção Escrita (PE) + Error Clinic (EC) — Merged
**Week**: 4 | **Month**: 1 | **Lesson**: 8/24
**Level**: Intermediate | **Duration**: 55–70 min
**Text types**: PR Description, Commit Message
**Lesson role**: Aula 2 of the week — Production & Self-Correction (follows the AR analysis lesson)

> **Month objective**: The student can participate in standups, write on Slack, and perform code reviews in English with confidence.

---

## Pre-Lesson Note for the Mentor

Students already completed the analysis lesson (Aula 1 / Lesson 7) where they identified patterns in good and bad PR descriptions and commit messages. This lesson builds directly on that. Do **not** re-explain concepts from scratch — reference what they observed. Push them to produce immediately.

---

## Warm-Up — Patterns from the Analysis Lesson (5 min)

**Goal**: Activate prior knowledge before producing. No new content — only recall.

Ask the student (pick 2–3 questions):

1. "What was the first thing missing from the bad PR you analyzed?"
2. "What verb tense do we use in commit messages? Give me an example."
3. "What's the difference between a PR *title* and a PR *summary*? What goes in each?"
4. "Complete this commit: `_______ null pointer exception in payment service`"
5. "What made the strong PR description you read different from the weak one? Name two things."

**Expected recall from the AR lesson:**
- Commit messages use the **imperative mood** (`Fix`, `Add`, `Remove`, `Refactor` — not `Fixed`, `Adding`, `I fixed`)
- A PR needs: what changed + why it changed + how to test it
- Vague titles (`"fixes"`, `"update"`) are rejected in international teams
- Context for reviewers matters — they don't always know the backstory

---

## Section 1 — Anatomy Quick Reference (keep visible during exercises)

Use this as a cheat sheet. Students should not re-read it — just reference it during production.

### Commit Message Structure
```
<type>(<scope>): <short imperative description>

[Optional body: what changed and why — max 72 chars per line]

[Optional footer: closes #issue, breaking change notice]
```

**Types**: `feat`, `fix`, `refactor`, `chore`, `docs`, `test`, `perf`

**Examples:**
```
feat(auth): add refresh token rotation on login
fix(order): prevent duplicate charge on payment retry
refactor(user): extract address validation to service layer
```

---

### PR Description Structure
```
## What changed
[1–3 sentences. What did you add, fix, or remove?]

## Why
[1–2 sentences. What problem does this solve? Link issue/ticket if applicable.]

## How to test
[Numbered steps a reviewer can follow to verify the change manually or via tests.]

## Notes for reviewers  (optional)
[Anything that needs extra attention, known trade-offs, open questions.]
```

---

## Section 2 — Scaffolded Writing Tasks (30 min total)

### Writing Task 1 — Commit Message (5 min)
**Scaffold level**: High (sentence starters provided)

**Context:**
You are a backend developer at a Brazilian fintech processing R$2B/month in transactions. You just fixed a bug in the `OrderService` class in a Spring Boot (Java) application: when a customer retried a failed payment, the system was creating a duplicate charge because the idempotency key was not being validated before inserting a new order record.

**Your task**: Write **one commit message** following the conventional commits format.

**Requirements:**
- Use the correct `type` (`fix`, `feat`, `refactor`...)
- Scope: `order`
- Description: imperative mood, max 72 characters
- Optional body: 1–2 lines explaining what was wrong and how you fixed it

**Word count target**: Title line: 5–10 words. Body: 15–30 words.

**Phrase bank for Task 1:**
| Starter / Phrase | Use for |
|---|---|
| `prevent duplicate ... when ...` | Describing a guard/validation fix |
| `validate ... before ...` | Describing a check added |
| `idempotency key was not checked` | Body: explaining the root cause |
| `add guard against ...` | Describing a defensive fix |
| `ensure ... is unique` | Describing uniqueness enforcement |

**Write here** (production space — attempt before reading the model):

```
[your commit here]
```

---

**Model Answer (read AFTER attempting):**

```
fix(order): prevent duplicate charge on payment retry

Idempotency key was not validated before inserting a new order record.
Added a uniqueness check in OrderService before persisting the entity.
```

**Annotations:**
- ✅ `fix` — correct type for a bug fix
- ✅ `(order)` — precise scope, matches the class/domain
- ✅ `prevent` — imperative mood, active verb
- ✅ Body explains the **root cause** (what was broken) and the **solution** (what you did) — gives reviewers full context in under 30 words
- ✅ No "I fixed", no gerunds (`fixing`), no past tense in the title

---

### Writing Task 2 — PR Title + Summary Section (8 min)
**Scaffold level**: Medium (structure provided, starters available)

**Context:**
Your team at a SaaS company (Node.js / Express API, 500k MAU) is rolling out a new feature: **email notification when a user's subscription is about to expire**. You built the backend logic: a scheduled job (`cron`) runs daily, queries users whose subscription expires within 7 days, and triggers emails via SendGrid. You covered it with integration tests.

**Your task**: Write:
1. A PR **title** (one line, max 60 chars)
2. The **"What changed"** section of the PR description (3–5 sentences)
3. The **"Why"** section (2–3 sentences)

**Word count target**: Title: 6–10 words. What changed: 40–70 words. Why: 20–40 words.

**Phrase bank for Task 2:**
| Phrase | When to use |
|---|---|
| `Implement ... notification for ...` | PR title for a new feature |
| `Add scheduled job that ...` | Describing a cron/background task |
| `This PR introduces ...` | Opening a "What changed" section |
| `queries users whose ... expires within` | Describing the logic |
| `sends an email via [service] when` | Describing the trigger |
| `This addresses the need for ...` | Opening a "Why" section |
| `Previously, users had no way to ...` | Contrasting old vs. new behavior |
| `reduces churn by ...` | Connecting to business value |

**Write here:**

```
Title: 

## What changed


## Why

```

---

**Model Answer (read AFTER attempting):**

```
feat: implement subscription expiry email notification
```

```markdown
## What changed
This PR introduces a daily scheduled job (cron) that queries all users whose
subscriptions expire within 7 days and triggers a transactional email via
SendGrid. The job runs at 8:00 AM UTC and is idempotent — repeated runs on
the same day do not send duplicate emails. Integration tests cover the query
logic and the email dispatch.

## Why
Users currently have no visibility into upcoming subscription renewals, which
contributes to involuntary churn. This feature gives them a 7-day warning so
they can update payment methods or renew proactively. Closes #482.
```

**Annotations:**
- ✅ Title uses `feat:` prefix + verb `implement` (imperative) + clear feature name
- ✅ "What changed" names the mechanism (`scheduled job`), the tool (`SendGrid`), the behavior (`idempotent`), and the coverage (`integration tests`) — a reviewer immediately understands scope
- ✅ "Why" connects to a **business metric** (`involuntary churn`) — not just a technical description
- ✅ `Closes #482` — links the PR to the ticket automatically
- ⚠️ Notice: no sentence starts with "I". The code speaks, not the developer.

---

### Writing Task 3 — Full PR Description (17 min)
**Scaffold level**: Low (structure only — produce independently)

**Context:**
You work on the backend team of a B2B logistics platform built in Java (Spring Boot + PostgreSQL). The team has 8 engineers across Brazil, the US, and Portugal. PRs are reviewed asynchronously — reviewers may look at your PR 6 hours after you open it.

You just completed a **refactor of the authentication module**:
- Extracted JWT token validation logic from `AuthController` into a new `JwtTokenValidator` service class
- Moved token blacklisting (logout) from an in-memory `HashSet` to a Redis key with TTL equal to the token's remaining expiry time
- Added unit tests for `JwtTokenValidator` covering valid tokens, expired tokens, and blacklisted tokens
- **No behavior change** — existing endpoints still work exactly the same
- This was motivated by a bug report (#391) where the in-memory blacklist was cleared on server restart, allowing reuse of logged-out tokens

**Your task**: Write the **complete PR description** using the anatomy structure from Section 1.

Include all four sections: `What changed`, `Why`, `How to test`, and `Notes for reviewers`.

**Requirements:**
- `What changed`: mention all 3 code changes (extraction, Redis migration, tests)
- `Why`: mention the bug (without jargon — your Portuguese colleague and your US colleague both read this)
- `How to test`: numbered steps, at least 3 steps
- `Notes for reviewers`: flag at least one trade-off or decision point

**Word count target**: 120–200 words total.

**Write here:**

```markdown
## What changed


## Why


## How to test


## Notes for reviewers

```

---

**Model Answer (read AFTER attempting):**

```markdown
## What changed
Extracted JWT token validation logic from `AuthController` into a dedicated
`JwtTokenValidator` service class. Migrated the token blacklist (used on
logout) from an in-memory `HashSet` to a Redis key with a TTL matching the
token's remaining expiry time. Added unit tests for `JwtTokenValidator`
covering valid, expired, and blacklisted token scenarios.

## Why
The in-memory blacklist was reset on every server restart, which allowed
users to reuse tokens after logging out — a security gap reported in #391.
Moving to Redis ensures the blacklist persists across restarts and scales
across multiple instances. No existing API behavior changes.

## How to test
1. Run the unit tests: `./mvnw test -pl auth-service`
2. Log in, copy the token, then call `POST /auth/logout`
3. Attempt to use the same token on any protected endpoint — expect `401 Unauthorized`
4. Restart the server and repeat step 3 — the token should still be rejected

## Notes for reviewers
Redis TTL is set to `token.getExpiresAt() - now()`. If the clock skew between
the auth service and Redis is > 1s, short-lived tokens may not be blacklisted
correctly. We can address this in a follow-up if needed. Open to feedback.
```

**Annotations:**
- ✅ "What changed" uses bullet-style sentences — each sentence = one change. Reviewers can scan quickly.
- ✅ "Why" explains the **security implication** without over-explaining — trust your readers' technical level
- ✅ `No existing API behavior changes` — critical sentence. Saves reviewers from checking all endpoints manually.
- ✅ "How to test" is a **reproducible script** — anyone on any timezone can verify independently
- ✅ "Notes for reviewers" flags a **known trade-off** + invites feedback without sounding defensive
- ✅ Issue reference (`#391`) is in "Why" — connects the fix to its motivation

---

## Section 3 — Error Clinic (15 min)

### The 10 Most Common Errors Brazilian Devs Make in PRs and Commits

Work through each error. For each one: read the wrong version, identify what's wrong before reading the explanation, then study the corrected version.

---

**Error 1 — Wrong verb form in commit message**

❌ Wrong:
```
Fixed the bug in the payment service
```
Identified problems:
- Uses past tense (`Fixed`) instead of imperative mood
- No type/scope prefix
- "the bug" — which bug? vague

✅ Corrected:
```
fix(payment): prevent double charge on failed card retry
```

📖 **Why + Memorable Rule:**
Git commit messages follow the **imperative mood** because they complete the sentence: *"If applied, this commit will: [message]."* Would you say "If applied, this commit will **Fixed** the bug"? No. You say "will **fix**". Think of it as a command to the codebase.

> **Rule**: If your commit message reads naturally after "This commit will ___", you're using the right form.

---

**Error 2 — False cognate: "implement" vs. "implment" / misuse of "realize"**

❌ Wrong:
```
## What changed
I realized a new cache layer for the product listing endpoint.
```
Identified problems:
- `realizar` in Portuguese means "to implement/execute" — in English, `realize` means "to become aware of"
- Starts with "I" — PR descriptions describe code actions, not developer actions

✅ Corrected:
```
## What changed
Added a Redis cache layer to the product listing endpoint.
```

📖 **Why + Memorable Rule:**
`Realizar` → `implement`, `build`, `add`, `introduce`, `set up` — **never** `realize`.

> **Rule**: "I realized I need to use `implement` instead of `realize`." — use this sentence to remember the correct meaning of both words.

---

**Error 3 — Missing "Why" section (the most common structural gap)**

❌ Wrong:
```
## What changed
Updated the `UserRepository` query to use a JOIN instead of N+1 queries.
```
*(No "Why" section.)*

Identified problems:
- Reviewer doesn't know if this was a performance problem, a bug, or an arbitrary choice
- Forces reviewers to ask questions in comments — slows down the review
- Makes the PR look immature

✅ Corrected:
```
## What changed
Updated `UserRepository` to use a single JOIN query instead of issuing
one query per user record (N+1 pattern).

## Why
The `/api/users` endpoint was timing out under load (>500 concurrent users)
because it was executing up to 2,000 individual queries per request.
This change reduces it to a single query. Closes #317.
```

📖 **Why + Memorable Rule:**
A PR without a "Why" forces reviewers to either guess or ask. Every question a reviewer has to ask adds at least 3 hours of delay in an async international team.

> **Rule**: "If I left this team tomorrow, would a new engineer understand WHY this change exists from my PR description alone?"

---

**Error 4 — Over-formal / stiff language that sounds machine-translated**

❌ Wrong:
```
## Why
It was verified that the aforementioned functionality presented critical
deficiencies with respect to the management of authentication tokens,
necessitating the implementation of corrective measures.
```
Identified problems:
- Reads like a legal document or formal Portuguese report
- `aforementioned`, `with respect to`, `necessitating` — over-formal for a PR
- Passive voice hides who verified what
- Says nothing concrete

✅ Corrected:
```
## Why
The token validation logic in `AuthController` was not handling expired tokens
correctly, causing authenticated users to get 500 errors instead of 401s.
This refactor fixes the handling and moves the logic to a dedicated service
for easier testing.
```

📖 **Why + Memorable Rule:**
PR descriptions are **professional but conversational** — closer to a clear technical email than a formal report. If your Portuguese professor would approve of the style, it's probably too formal for GitHub.

> **Rule**: Write as if explaining to a senior colleague over a video call — clear, direct, no ceremony.

---

**Error 5 — Vague commit scope ("update", "change", "fix things")**

❌ Wrong:
```
update user stuff
```
```
fix
```
```
changes
```
Identified problems:
- Tells reviewers and `git log` users nothing
- Makes `git bisect` useless when debugging regressions
- Looks unprofessional in an international team's history

✅ Corrected:
```
refactor(user): move address validation to UserValidationService
fix(auth): return 401 instead of 500 for expired JWT tokens
feat(product): add pagination support to /api/products endpoint
```

📖 **Why + Memorable Rule:**
Your commit history is documentation. In 6 months, someone (including future-you) will run `git log --oneline` trying to find when a bug was introduced. "update user stuff" is a dead end.

> **Rule**: Your commit message should answer: "What exactly changed, and in what part of the system?"

---

**Error 6 — Wrong article usage ("the" vs. "a" vs. nothing)**

❌ Wrong:
```
Add the validation for the required fields in the registration form
```
(*"the" used as if the reviewer already knows which form — but this is first mention*)

❌ Also wrong:
```
Fix null pointer exception in a UserService
```
(*`a UserService` — there's only one, use `the`*)

✅ Corrected:
```
Add required field validation to the user registration form
fix(user): resolve NullPointerException in UserService when email is null
```

📖 **Why + Memorable Rule:**
- Use `a/an` for first mention of something not yet established as shared context
- Use `the` when there's only one, or when it's already been mentioned
- Use **no article** with proper names of classes, services, methods: `UserService`, `OrderRepository`, `AuthController`

> **Rule**: Class and service names are proper nouns — they don't take articles. `the UserService` → `UserService`.

---

**Error 7 — "How to test" section with no actionable steps**

❌ Wrong:
```
## How to test
Just run the tests and check if it works.
```
Identified problems:
- "Just" is dismissive — implies it's obvious, alienates reviewers who don't know the module
- "Check if it works" is not a test — what does "works" mean?
- A reviewer in a different timezone cannot ask follow-up questions

✅ Corrected:
```
## How to test
1. Check out this branch and run: `./mvnw test -pl user-service`
2. Start the application locally: `./mvnw spring-boot:run`
3. Send a POST to `/api/users/register` with an empty `email` field
4. Expect response: `400 Bad Request` with body `{"field": "email", "error": "required"}`
5. Repeat with a valid payload — expect `201 Created`
```

📖 **Why + Memorable Rule:**
"How to test" is a **recipe**, not a comment. Anyone should be able to follow it blindly and reach a clear pass/fail result.

> **Rule**: Every test step should have an **action** and an **expected result**. "Do X → expect Y."

---

**Error 8 — Starting every sentence in a PR with "I"**

❌ Wrong:
```
## What changed
I added a new endpoint for retrieving user preferences. I also refactored
the service layer because I found it was too coupled. I wrote tests for the
new functionality.
```
Identified problems:
- "I, I, I" — sounds like a personal diary, not a technical document
- The focus is on the developer, not the code
- Reads as immature in most international engineering cultures

✅ Corrected:
```
## What changed
Added a `GET /api/users/{id}/preferences` endpoint that returns the user's
notification and display preferences. Decoupled `PreferenceService` from
`UserService` to simplify unit testing. Added integration tests covering
the new endpoint's happy path and 404 case.
```

📖 **Why + Memorable Rule:**
In technical writing, the subject is the **system or the code**, not the author. The PR merges code, not you.

> **Rule**: Start sentences with what changed (`Added`, `Removed`, `Moved`, `Fixed`, `Introduced`), not who changed it.

---

**Error 9 — Mixing Portuguese words or PT-BR abbreviations**

❌ Wrong:
```
fix(pedido): corrigir bug no fluxo de pagamento
```
```
## Why
This was affecting the fluxo de checkout when the cartão de crédito was declined.
```
Identified problems:
- `pedido`, `fluxo`, `cartão de crédito` — any non-Portuguese speaker on the team is excluded
- Even if your whole team is Brazilian now, the codebase and its history are permanent

✅ Corrected:
```
fix(order): prevent checkout flow from breaking on declined card
```
```
## Why
When a credit card payment was declined, the checkout flow was throwing an
unhandled exception instead of returning a user-friendly error response.
```

📖 **Why + Memorable Rule:**
Your PR description lives in the repository forever. Even if everyone on your team today speaks Portuguese, the next hire may not — and that person will read your PR history.

> **Rule**: If the repository is in English, everything in it is in English. No exceptions.

---

**Error 10 — Too much detail in the title, not enough in the body**

❌ Wrong:
```
Title: Fix the bug where UserService throws NullPointerException when
the user does not have an email set and tries to reset their password
via the forgot password flow in the authentication module
```
*(Title is 25 words. Body is empty.)*

Identified problems:
- Titles should be scannable at 60 characters or less
- All that detail belongs in the body
- GitHub truncates long titles in PR lists

✅ Corrected:
```
Title: fix(auth): handle null email in password reset flow

## What changed
Added a null check for `email` in `UserService.initiatePasswordReset()`.
If the user has no email on record, the method now throws a
`UserEmailNotFoundException` instead of a `NullPointerException`.

## Why
Users created via OAuth (Google/GitHub) do not always have an email set.
When they tried to use "Forgot Password", the API returned 500. Now it
returns 422 with a clear error message. Closes #204.
```

📖 **Why + Memorable Rule:**
The title is a **headline** — it gets people to open the PR. The body is where you tell the full story.

> **Rule**: Title = one clear sentence, ≤ 60 chars. Everything else goes in the body sections.

---

### Mini-Drill — Fix These 5 Sentences (5 min)

Correct each sentence in place. Write your corrected version below each one.

**1.**
```
❌  Adding a new feature for export the report to PDF format
✅  Your correction: ___________________________________
```

**2.**
```
❌  fix(cart): I fixed the problem where the cart was loosing items
✅  Your correction: ___________________________________
```

**3.**
```
❌  ## Why
    We needed to do this because the system was not working correctly.
✅  Your correction: ___________________________________
```

**4.**
```
❌  refactor(the UserService): improve the code quality and make it more better
✅  Your correction: ___________________________________
```

**5.**
```
❌  ## How to test
    Open the app and test the login. You will see it works now.
✅  Your correction: ___________________________________
```

---

**Mini-Drill Answer Key:**

1. `feat(report): add PDF export for reports`
   *(Remove gerund `Adding` → imperative `Add`; fix infinitive after `export`; add type/scope)*

2. `fix(cart): prevent cart items from being lost between sessions`
   *(Remove "I fixed"; `loosing` → `losing`; describe the behavior, not the action)*

3. `## Why` → `The checkout cart was clearing item selections when users navigated away and returned, causing a 40% increase in cart abandonment reported in #298.`
   *(Replace vague "not working correctly" with the specific symptom + metric + ticket)*

4. `refactor(UserService): simplify service layer and remove dead code`
   *(No article before class name; remove "the"; `more better` → single comparative; be specific)*

5. `## How to test` → `1. Go to /login with credentials test@example.com / password123\n2. Expect redirect to /dashboard with status 200\n3. Try invalid credentials — expect 401 with message "Invalid credentials"`
   *(Replace vague instruction with numbered steps, each with action + expected result)*

---

## Section 4 — Speed Round (5 min)

### 5 Commit Messages in Under 5 Minutes

Set a timer. Write one commit message per scenario. No overthinking — go with your first instinct. Review after the timer.

**Scenario 1:**  
You renamed the `getUser` method to `findUserById` in `UserService` and updated all callers. No logic changed.

```
Your commit: ___________________________________
```

**Scenario 2:**  
You added a `Content-Security-Policy` header to all API responses in the security filter chain.

```
Your commit: ___________________________________
```

**Scenario 3:**  
You removed the `@Deprecated` method `processPaymentV1` from `PaymentService` — it had been unused for 6 months.

```
Your commit: ___________________________________
```

**Scenario 4:**  
You updated the `jackson-databind` dependency from `2.13.0` to `2.15.2` to patch a known deserialization vulnerability (CVE-2023-35116).

```
Your commit: ___________________________________
```

**Scenario 5:**  
You added a `GET /api/health` endpoint that returns `{ "status": "ok", "version": "1.4.2" }` for monitoring.

```
Your commit: ___________________________________
```

---

**Speed Round Reference Answers:**

| # | Strong example |
|---|---|
| 1 | `refactor(user): rename getUser to findUserById for clarity` |
| 2 | `chore(security): add Content-Security-Policy header to all responses` |
| 3 | `chore(payment): remove deprecated processPaymentV1 method` |
| 4 | `chore(deps): upgrade jackson-databind to 2.15.2 (CVE-2023-35116)` |
| 5 | `feat(ops): add /api/health endpoint with version info` |

**Self-check:**
- Did you use imperative mood on all 5? ✓/✗
- Did you include type + scope on all 5? ✓/✗
- Are all titles ≤ 60 characters? ✓/✗
- Are all descriptions specific (not "update", "fix things", "changes")? ✓/✗

---

## Section 5 — Self-Evaluation Checklist

Use this to score your **Writing Task 3** (the full PR description). Be honest.

```
Before submitting, verify:

STRUCTURE
[ ] 1. The PR has all four sections: What changed / Why / How to test / Notes for reviewers
[ ] 2. The title is ≤ 60 characters and uses imperative mood with a type prefix

CONTENT — WHAT CHANGED
[ ] 3. Every code change is mentioned (extraction, Redis migration, tests — or equivalent)
[ ] 4. No behavioral change? Stated explicitly ("No existing API behavior changes")

CONTENT — WHY
[ ] 5. The reason connects to a real problem, not just "to improve the code"
[ ] 6. The issue/ticket number is referenced (e.g., Closes #391)

CONTENT — HOW TO TEST
[ ] 7. Steps are numbered and each step has an action AND an expected result
[ ] 8. A teammate who has never seen this code could follow the steps independently

LANGUAGE
[ ] 9. No sentence starts with "I" — subjects are actions or code components
[ ] 10. No Portuguese words, vague terms ("stuff", "things"), or false cognates ("realize")
```

**Scoring:**
- 9–10 ✅: Ready to open PRs on international teams. Strong work.
- 7–8 ✅: Good foundation. Review the items you missed and rewrite those sections.
- 5–6 ⚠️: Revisit the anatomy section and the Error Clinic. Rewrite the PR before the next lesson.
- < 5 🔁: Book extra practice time. Work through the Error Clinic again with the mentor.

---

## Section 6 — Error Patterns Specific to Brazilian Devs

A focused summary of the patterns to internalize — not to re-read every session, but to revisit monthly.

| Pattern | Trigger word / phrase | Replace with |
|---|---|---|
| False cognate | `realize` (meaning fazer/executar) | `implement`, `add`, `build` |
| False cognate | `actually` (meaning atualmente) | `currently`, `at the moment` |
| False cognate | `pretend` (meaning fingir/tentar) | `attempt`, `try to` |
| Over-formality | `aforementioned`, `with respect to`, `necessitating` | Drop them entirely — rewrite plainly |
| PT-BR literal | `"in the moment that"` | `"when"` |
| PT-BR literal | `"in case of success"` | `"on success"`, `"if successful"` |
| Verb form | `Adding`, `Fixed`, `I added` in commit title | `Add`, `Fix`, `Remove` (imperative) |
| Article error | `the UserService`, `a authentication` | `UserService`, `authentication` (no article) |
| Vagueness | `update`, `improve`, `fix things`, `changes` | Name the specific class, method, or behavior |
| I-focus | `I implemented`, `I refactored`, `I noticed` | `Implemented`, `Refactored`, `Identified` |

---

## Section 7 — Homework

Due before **Lesson 9 (Aula 1, Week 5)**.

---

### Task 1 — Write 2 Complete PR Descriptions in English

**PR 1 — Feature:**  
You implemented a **rate limiter** on the `POST /api/auth/login` endpoint in your Node.js/Express API. After 5 failed login attempts from the same IP within 10 minutes, the endpoint returns `429 Too Many Requests` and blocks further attempts for 15 minutes. You used the `express-rate-limit` library. Write the full PR description (all 4 sections).

**PR 2 — Bug Fix:**  
In your Spring Boot application, the `GET /api/orders/{id}` endpoint was returning `200 OK` with an empty body instead of `404 Not Found` when the order didn't exist. You fixed the `OrderService` to throw an `OrderNotFoundException`, which the global exception handler maps to `404`. Write the full PR description (all 4 sections).

**Requirements for both:**
- All 4 sections present
- Title ≤ 60 chars with type prefix
- At least 3 numbered test steps in "How to test"
- Pass all 10 items on the self-evaluation checklist before submitting

---

### Task 2 — Rewrite Your Last 10 Commits in English

Go to your most active repository and run:
```bash
git log --oneline -10
```

For each commit:
1. Read the original message
2. Rewrite it following conventional commits format (`type(scope): description`)
3. If the original was in Portuguese, translate + improve it
4. If the original was vague, make it specific

Write the 10 rewrites in a text file or directly in your next lesson notes. Be ready to explain one of them in class.

---

### Task 3 — Vocabulary in Context (15 min max)

Find 3 commit messages or PR descriptions in an **open-source Java or Node.js project on GitHub** that you think are well-written. For each one:
- Copy the link
- Identify 2 phrases you didn't know or wouldn't have used
- Write a sentence using each phrase in a different context

*(Suggested repos: `spring-boot`, `nestjs/nest`, `expressjs/express`, `typeorm/typeorm`)*

---

---

## Section 8 — Mentor's Live Practice Card

> **How to use this section**: Hand the student the "Feature Brief" below (or read it aloud). Give them 20–25 minutes to produce the commit messages and PR description independently. Debrief using the Self-Evaluation Checklist (Section 5).

---

### Feature Brief — User Preferences API

> Copy and share this with the student. Do NOT show the hints below the line.

---

**Context:**  
You are a backend developer on a SaaS platform (Java Spring Boot or Node.js — your choice). The product team just shipped a new feature: **user notification preferences**. Your task in this sprint was to build the backend for it.

**What you built:**

1. Created a `UserPreferences` entity with four fields: `emailNotifications` (boolean), `pushNotifications` (boolean), `language` (enum: `en`, `pt`, `es`), and `timezone` (string, e.g. `"America/Sao_Paulo"`)
2. Created `UserPreferencesService` with two methods: `getPreferences(userId)` and `updatePreferences(userId, dto)`
3. Exposed two REST endpoints:
   - `GET /api/users/{id}/preferences` — returns the user's current preferences
   - `PATCH /api/users/{id}/preferences` — updates one or more fields (partial update)
4. Added input validation: invalid `timezone` values return `422 Unprocessable Entity`; accessing another user's preferences returns `403 Forbidden`
5. Added unit tests for `UserPreferencesService` and integration tests for both endpoints

**No breaking changes.** Existing user endpoints are unaffected.  
**Related ticket**: #512

---

**Your task:**

1. Write **3 commit messages** — one per logical change (entity/model, service + endpoints, tests). Use conventional commits format.
2. Write a **complete PR description** with all 4 sections: `What changed`, `Why`, `How to test`, `Notes for reviewers`.

**Word count target**: Each commit title: ≤ 60 chars. Full PR description: 120–200 words.

---

**Commit messages — write here:**

```
Commit 1: ___________________________________

Commit 2: ___________________________________

Commit 3: ___________________________________
```

**PR description — write here:**

```markdown
## What changed


## Why


## How to test


## Notes for reviewers

```

---

### Reference Answers *(for mentor use only — do not share before the student attempts)*

**Commit messages:**

```
feat(preferences): add UserPreferences entity with notification and locale fields

feat(preferences): expose GET and PATCH endpoints for user preferences

test(preferences): add unit and integration tests for preferences service and API
```

**PR description:**

```markdown
## What changed
Added a `UserPreferences` entity storing per-user notification settings
(`emailNotifications`, `pushNotifications`), `language`, and `timezone`.
Exposed `GET /api/users/{id}/preferences` and `PATCH /api/users/{id}/preferences`
for reading and partially updating preferences. Added input validation and
unit + integration test coverage for both endpoints.

## Why
Users had no way to control notification delivery or set their preferred
language and timezone. This unblocks the frontend team and is a prerequisite
for the scheduled notification feature in the next sprint. Closes #512.

## How to test
1. Run the test suite: `./mvnw test -pl user-service` (or `npm test`)
2. Start the application and call `GET /api/users/1/preferences` — expect `200` with default values
3. Call `PATCH /api/users/1/preferences` with `{"timezone": "America/Sao_Paulo"}` — expect `200` with updated field
4. Call `PATCH /api/users/1/preferences` with `{"timezone": "InvalidZone"}` — expect `422 Unprocessable Entity`
5. Call `GET /api/users/2/preferences` while authenticated as user 1 — expect `403 Forbidden`

## Notes for reviewers
Timezone validation uses `ZoneId.of()` (Java) / the `Intl` API (Node) — throws on invalid input. I considered a whitelist approach but this scales better with IANA updates. Open to feedback on the validation strategy.
```

**Debrief checklist for the mentor:**
- Did the student use imperative mood in all 3 commits?
- Did commits have the correct `type(scope):` prefix?
- Does the PR "Why" mention the ticket (#512) and the business motivation?
- Are the "How to test" steps numbered with action + expected result?
- Does "Notes for reviewers" explain a trade-off rather than just summarizing the code?

---

*End of Lesson 8 — PRsAndCommits Writing Practice*
*Next lesson (Lesson 9): Code Review Comments — how to give and receive feedback in English without sounding rude or passive-aggressive.*
