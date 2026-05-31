# Analyzing Great PR Descriptions & Commit Messages — Analysis Lesson Plan
**Method**: Análise de Material Real (AR)
**Week**: 4 | **Month**: 1 | **Lesson**: 7/24
**Level**: Intermediate | **Duration**: 45–60 min
**Material type**: PR Description / Commit Message

---

## Month Objective
> O aluno consegue participar de standups, escrever no Slack e fazer code reviews em inglês com confiança.

---

## Section 1 — Why Analyze Real Material (5 min)

### What We Will Observe
- **Tone**: professional, direct, collaborative — never casual or vague
- **Vocabulary**: action verbs, technical nouns, scoped language ("this PR", "this commit")
- **Structure**: title → context → change → impact → verification
- **Register**: written async communication — must be self-contained, not rely on verbal context

### Why This Matters for Your Career
PR descriptions and commit messages are **permanent, searchable artifacts**. Your international teammates read them without you present to explain. A weak commit message is noise in `git log`; a weak PR description creates unnecessary back-and-forth review cycles.

In international teams:
- A well-written PR description signals **seniority and communication maturity**
- Commit messages are used in **changelogs, release notes, and incident post-mortems**
- Reviewers decide how much attention to give your PR based on **the first 3 lines of the description**
- `git blame` will show your commit message to engineers you have never met, years from now

---

## Section 2 — Material for Analysis

### PR Descriptions

---

#### PR #1 — ⚠️ Needs Improvement
> **Context**: Backend Node.js API, mid-sprint, auth service

**Title**: `fix auth`

**Description**:
```
Fixed the auth problem. Was not working before, now it works.
Testing was done locally.
```

---

#### PR #2 — ✅ Good
> **Context**: Java Spring Boot, payment service, refactor sprint

**Title**: `refactor: extract PaymentGatewayClient from OrderService`

**Description**:
```
## What changed
Extracted the PaymentGatewayClient logic from OrderService into its own class.
OrderService was doing too much — violating SRP.

## Why
We were seeing test failures in OrderServiceTest because mocking PaymentGateway
was coupled to OrderService internals. This separation makes unit testing easier
and aligns with the hexagonal architecture pattern we adopted in Q3.

## How to test
- Run `./mvnw test -pl payment-service`
- Existing OrderServiceTest should pass without changes
- New PaymentGatewayClientTest covers the extracted logic

## Notes
No API contract changes. No DB migrations required.
```

---

#### PR #3 — ⚠️ Needs Improvement
> **Context**: Node.js backend, feature branch, new endpoint

**Title**: `new feature for users`

**Description**:
```
Added the new endpoint that was requested.
Please review.

Some things might need to be changed still.
```

---

#### PR #4 — ⭐ Excellent
> **Context**: Node.js/TypeScript API, authentication service, security sprint

**Title**: `feat(auth): add refresh token rotation with sliding window expiry`

**Description**:
```
## Summary
Implements refresh token rotation as described in AUTH-412. When a refresh token
is used, it is immediately invalidated and a new one is issued. This prevents
token replay attacks and limits the blast radius of a leaked refresh token.

## What changed
- `TokenService`: added `rotateRefreshToken(userId, oldToken)` method
- `AuthController`: updated `/auth/refresh` to call rotation instead of simple reissue
- `RefreshToken` entity: added `replacedByToken` field to track rotation chain
- Added `TokenRotationCleanupJob` — scheduled daily to purge expired token chains

## Why
The current implementation reuses the same refresh token indefinitely, which is
a security risk (OWASP A07: Identification and Authentication Failures). Rotation
ensures a stolen token can only be used once before detection.

## How to test
1. Log in and capture the refresh token from the response cookie
2. POST `/auth/refresh` — you should receive a **new** refresh token
3. Attempt to reuse the original refresh token — expect `401 Token already rotated`
4. Run `npm run test:auth` — all 34 tests should pass

## Breaking changes
None for API consumers. Cookie name and endpoint path unchanged.

## Checklist
- [x] Unit tests added
- [x] Integration test updated
- [x] No secrets in code
- [x] ENV vars documented in `.env.example`
```

---

### Commit Messages

---

#### Commit A — ⚠️ Needs Improvement
```
fixed the bug in the login
```

---

#### Commit B — ⚠️ Needs Improvement
```
adjustments
```

---

#### Commit C — ✅ Good
```
fix: prevent null pointer in UserService when email is missing
```

---

#### Commit D — ✅ Good
```
feat(orders): add pagination to order history endpoint

Added limit/offset query params to GET /api/orders.
Default limit is 20. Max limit is 100.
Resolves #341.
```

---

#### Commit E — ⭐ Excellent
```
fix(auth): invalidate all sessions on password reset

Previously, changing a password only updated the hash but did not
invalidate existing JWT tokens or refresh tokens. A user whose
account was compromised could not fully revoke attacker access.

This commit clears the user's token family in Redis and sets a
`passwordChangedAt` timestamp. The JWT middleware now rejects tokens
issued before this timestamp.

Closes #589
```

---

#### Commit F — ⭐ Excellent
```
refactor(payments): extract Stripe client into PaymentGatewayAdapter

No behavior change. Prepares for multi-gateway support (issue #612).
```

---

## Section 3 — Guided Analysis (20 min)

### Analyzing PR #1 — ⚠️ Needs Improvement

**Questions:**

1. What information is missing from this PR description?
2. What is the tone? Is it professional?
3. What would a reviewer need to do that the author should have done?

**Model answers:**

```
fix auth                          ← ❌ No type prefix, no scope, no specificity
                                     A reviewer cannot understand the change
                                     from the title alone.

Fixed the auth problem.           ← ❌ Past tense ("Fixed") — commit/PR titles
                                     should use imperative mood.
Was not working before,           ← ❌ No explanation of root cause. What problem?
now it works.                        What was "not working"?

Testing was done locally.         ← ❌ Passive voice obscures who tested what.
                                     No test steps. "Done locally" means nothing
                                     to the reviewer.
```

**What is wrong:**
- No context (which part of auth? which bug? which ticket?)
- No motivation (why does this fix work?)
- No test instructions (how do I verify without running the whole app?)
- Past tense in title (use imperative: "Fix" not "Fixed")
- Vague language ("the auth problem", "it works")

---

### Analyzing PR #2 — ✅ Good

**Questions:**

1. What does this PR do well structurally?
2. What technical vocabulary is used effectively?
3. What could still be improved?

**Model answers:**

```
## What changed                   ← ✅ Clear section header — reviewer knows
                                     what to expect below.

Extracted the PaymentGatewayClient← ✅ Specific class names. Reviewer can verify
logic from OrderService into         immediately in the diff.
its own class.

OrderService was doing too much   ← ✅ References a known principle (SRP).
— violating SRP.                     This signals engineering maturity.

We were seeing test failures      ← ✅ Provides the observed symptom, not just
in OrderServiceTest because          the abstract reason.
mocking was coupled...

aligns with the hexagonal         ← ✅ References team decision ("adopted in Q3").
architecture pattern we              Shows awareness of broader context.
adopted in Q3.

No API contract changes.          ← ✅ Proactively answers reviewer's question:
No DB migrations required.           "Do I need to do anything after merging?"
```

**What could be improved:**
- No ticket/issue reference (`Closes #XXX`)
- No checklist (tests added? no breaking changes confirmed?)
- "No API contract changes" should be more visible — move it higher or add a "Breaking changes: None" section

---

### Analyzing PR #3 — ⚠️ Needs Improvement

**Questions:**

1. What does "the endpoint that was requested" tell a reviewer?
2. What does "some things might need to be changed still" communicate?
3. How would you rewrite the title?

**Model answers:**

```
new feature for users             ← ❌ No imperative, no type prefix, no specificity.
                                     "Users" of what? A feature for users is
                                     almost anything in the app.

Added the new endpoint            ← ❌ "The new endpoint" — which endpoint?
that was requested.                  "That was requested" — by whom? Where?
                                     No ticket, no Jira, no Slack reference.

Please review.                    ← ❌ Unnecessary filler. Every PR is a review
                                     request by definition.

Some things might need to be      ← ❌ This is alarming to a reviewer. It signals
changed still.                       the PR is not ready. Use a Draft PR status
                                     instead. This phrase transfers work back
                                     to the reviewer.
```

---

### Analyzing PR #4 — ⭐ Excellent

**Questions:**

1. How does the summary paragraph justify the existence of this PR?
2. What does "blast radius" mean in this context? Is it appropriate?
3. How does the "How to test" section reduce review time?

**Model answers:**

```
feat(auth):                       ← ✅ Conventional commits type + scope.
                                     Reviewer immediately knows: new feature,
                                     scoped to auth subsystem.

add refresh token rotation        ← ✅ Imperative mood. Specific feature name.
with sliding window expiry           Technical precision — "sliding window"
                                     signals the author understands the concept.

as described in AUTH-412          ← ✅ Ticket reference in the summary.
                                     Reviewer can read full requirements
                                     without asking.

limits the blast radius           ← ✅ "Blast radius" is a common DevSecOps term.
of a leaked refresh token.           Appropriate register for a security PR.

(OWASP A07: Identification        ← ✅ References the security standard.
and Authentication Failures)         Shows the change is grounded in
                                     industry best practices, not opinion.

expect `401 Token already         ← ✅ Specifies the exact expected behavior.
rotated`                             The reviewer can test this in 2 minutes
                                     without reading the code.

- [x] No secrets in code          ← ✅ Security-specific checklist item.
- [x] ENV vars documented            Reduces review anxiety about config leaks.
```

---

### Analyzing Commit Messages

#### Commit A — ⚠️ Needs Improvement
```
fixed the bug in the login        ← ❌ Past tense ("fixed")
                                  ← ❌ "the bug" — which bug?
                                  ← ❌ "in the login" — login form? login endpoint?
                                       login service?
                                  ← ❌ No type prefix (fix:)
                                  ← ❌ No ticket reference
```

#### Commit B — ⚠️ Needs Improvement
```
adjustments                       ← ❌ Single vague noun. Zero information.
                                  ← ❌ Reviewer cannot use this in git log,
                                       changelog, or blame.
                                  ← ❌ Common Brazilian dev pattern — "ajustes"
                                       translated literally. Avoid entirely.
```

#### Commit C — ✅ Good
```
fix:                              ← ✅ Conventional commit type
prevent null pointer              ← ✅ Imperative mood, describes the behavior
in UserService                    ← ✅ Scoped to specific class
when email is missing             ← ✅ Describes the condition (trigger)
```
**One improvement**: add a scope → `fix(users): prevent null pointer...`

#### Commit D — ✅ Good
```
feat(orders):                     ← ✅ Type + scope
add pagination to                 ← ✅ Imperative, specific
order history endpoint

Added limit/offset query params   ← ✅ Body explains the implementation detail
to GET /api/orders.               ← ✅ Includes the actual HTTP route
Default limit is 20.              ← ✅ Documents the default behavior
Max limit is 100.                 ← ✅ Documents constraints
Resolves #341.                    ← ✅ Links to ticket
```

#### Commit E — ⭐ Excellent
```
fix(auth):                        ← ✅ Type + scope
invalidate all sessions           ← ✅ Imperative, describes the action
on password reset                 ← ✅ Describes the trigger condition

Previously, changing a password   ← ✅ Body opens with "Previously" — classic
only updated the hash...             pattern to explain the old behavior
                                     before stating the new behavior.

This commit clears the            ← ✅ "This commit" — explicit subject.
user's token family in Redis         Describes the mechanism precisely.
and sets a `passwordChangedAt`       Uses backtick for code reference.
timestamp.

Closes #589                       ← ✅ Ticket closure in footer
```

#### Commit F — ⭐ Excellent
```
refactor(payments):               ← ✅ Type + scope, refactor = no behavior change
extract Stripe client             ← ✅ Action + object
into PaymentGatewayAdapter        ← ✅ Names the destination

No behavior change.               ← ✅ Single sentence that prevents reviewer alarm.
Prepares for multi-gateway           States future intent — gives context for
support (issue #612).                why the refactor exists.
```

---

## Section 4 — Extracted Patterns

### PR Description Patterns

| Pattern | Structure | Example from material | When to use |
|---|---|---|---|
| **Conventional title** | `type(scope): imperative description` | `feat(auth): add refresh token rotation with sliding window expiry` | All PRs — provides instant classification |
| **What changed block** | `## What changed` + bullet list of files/classes/methods | `TokenService: added rotateRefreshToken()` | PRs with 3+ changed components |
| **Why block** | `## Why` + observed problem + root cause | `A user whose account was compromised could not fully revoke attacker access` | Always — the most skipped section; the most valuable |
| **How to test** | Numbered steps + expected outcome per step | `Attempt to reuse the original token — expect 401` | Every PR. Skip only for trivial typo fixes |
| **Proactive no-impact statement** | `No [X] changes. No [Y] required.` | `No API contract changes. No DB migrations required.` | When a large diff might alarm reviewers |
| **Breaking changes section** | `## Breaking changes` + `None` or detailed list | `None for API consumers. Cookie name and endpoint path unchanged.` | Any PR that touches a public API, contract, or shared interface |
| **Ticket reference** | `Closes #N` / `Resolves #N` / `Related to #N` | `as described in AUTH-412` | Every PR linked to a tracked issue |
| **Security justification** | Reference to OWASP/CVE/standard + rationale | `OWASP A07: Identification and Authentication Failures` | Security PRs or compliance-sensitive changes |

**When NOT to use:**
- "How to test" section → NOT needed for documentation-only PRs or README updates
- "Breaking changes" section → NOT needed for internal/private modules with no consumers
- Long "Why" block → NOT needed for one-liner typo fixes; use inline comment instead

---

### Commit Message Patterns

| Pattern | Structure | Example from material | When to use |
|---|---|---|---|
| **Conventional commits subject** | `type(scope): imperative verb + object` | `fix(auth): invalidate all sessions on password reset` | Every commit — becomes standard in professional teams |
| **Condition trigger suffix** | `[action] when [condition]` | `prevent null pointer in UserService when email is missing` | Bug fixes where the trigger condition matters |
| **"Previously... This commit..."** | Body: old behavior → new behavior | `Previously, changing a password only updated the hash... This commit clears...` | Any fix or change where the old behavior needs explanation |
| **No behavior change declaration** | `No behavior change. Prepares for [X].` | `No behavior change. Prepares for multi-gateway support.` | Refactors — reassures reviewers nothing broke |
| **Footer ticket closure** | `Closes #N` or `Fixes #N` on its own line | `Closes #589` | Any commit that fully resolves a tracked issue |
| **Implementation detail in body** | Route, class name, config key, default value | `Default limit is 20. Max limit is 100.` | When the subject line cannot fit key constraints or defaults |

**When NOT to use:**
- Body paragraph → NOT needed when the subject line is already self-explanatory (e.g., `docs: fix typo in README`)
- `Closes #N` → Use `Related to #N` when a commit contributes to but does not fully resolve an issue
- Type `feat` → NOT for changes that don't add user-facing behavior (use `chore`, `refactor`, or `docs`)

---

## Section 5 — Anti-Patterns — What to Avoid

### Anti-Pattern 1 — Past Tense in Subject Line

```
❌ Weak version:
"Fixed the null pointer exception in PaymentService"

Problems:
- Uses past tense ("Fixed") — commit messages should read as instructions/commands
- Git log reads: "If you apply this commit, it [Fixed]..." — grammatically wrong
- Inconsistent with conventional commits spec (imperative mood required)
- Sounds like a status report, not a code record

✅ Improved version:
"fix(payments): prevent null pointer when order total is zero"

What changed:
- "Fixed" → "fix:" (type prefix) + imperative verb "prevent"
- Vague "null pointer exception" → specific trigger condition "when order total is zero"
- Scope added: "(payments)" — tells reviewers which module
```

---

### Anti-Pattern 2 — Vague Single-Word Commits

```
❌ Weak version:
"adjustments"
"corrections"
"changes"
"updates"
"wip"

Problems:
- Zero information content — might as well be no message
- Direct translation of Portuguese "ajustes", "correções", "alterações"
- Makes git log, git bisect, and changelogs useless
- Signals to international teammates that the author did not care
- "wip" is acceptable ONLY in draft PRs on your own branch — never merge it

✅ Improved version:
"refactor(checkout): simplify tax calculation logic"
"fix(api): correct status code for unauthenticated requests (401 not 403)"
"chore(deps): update Spring Boot to 3.2.1"

What changed:
- Specific verb (simplify, correct, update) replaces vague noun
- Scope added
- For the status code fix: includes the specific correction inline
```

---

### Anti-Pattern 3 — Transferring Work to the Reviewer

```
❌ Weak version:
"Some things might need to be changed still. Not sure about the validation logic.
Please check if this is the right approach."

Problems:
- Signals the PR is not ready — should be a Draft PR instead
- Creates reviewer anxiety: they now must decide what "some things" means
- "Not sure about the validation logic" is a comment, not a description
- "Please check if this is the right approach" invites an open-ended discussion
  when a specific question should be asked instead

✅ Improved version:
"## Open questions
- [ ] I'm not 100% sure whether validation should live in the service layer or the
  controller. I followed the pattern in UserService — please let me know if you'd
  prefer a different approach.

## Status
This PR is ready for review except for the open question above."

What changed:
- Vague uncertainty → specific scoped question
- References existing code ("the pattern in UserService") to give reviewer context
- Declares readiness clearly — no ambiguity
```

---

### Anti-Pattern 4 — Missing "Why" in PR Description

```
❌ Weak version:
"## What changed
Refactored the database connection pool configuration."

Problems:
- Tells the reviewer WHAT but not WHY — they cannot evaluate if the change is correct
  without understanding the motivation
- Makes approval a rubber stamp rather than a real review
- If the change causes a production incident, there is no written record of intent

✅ Improved version:
"## What changed
Refactored the database connection pool configuration.

## Why
We were hitting connection timeouts under peak load (observed in DataDog: ~12%
of requests affected during flash sales). The default pool size (10) was too small
for our traffic pattern. Increased max pool size to 50 and enabled connection
validation on borrow to prevent stale connection errors."

What changed:
- Added the observed symptom (connection timeouts, 12% of requests)
- Added the root cause (pool size too small)
- Added the specific change made (50, enabled validation on borrow)
- Now a reviewer can evaluate whether the numbers are correct
```

---

### Anti-Pattern 5 — Portuguese in Commit Messages and PR Descriptions

```
❌ Weak version:
"Corrigido o bug de autenticação"
"Adicionado novo endpoint para busca de usuários"
"feat: adiciona validação no formulário de login"

Problems:
- Not readable by international teammates — immediate trust deficit
- Many tools (GitHub changelogs, Jira integrations, release notes generators)
  consume commit messages — Portuguese breaks these workflows
- Signals code-switching: "this is my private branch" mindset in a shared codebase
- Even if the whole team is Brazilian today, new teammates or acquisitions may change this

✅ Improved version:
"fix(auth): resolve token mismatch on concurrent login attempts"
"feat(users): add full-text search endpoint for user directory"
"feat(login): add client-side validation for login form fields"

What changed:
- English throughout — consistent with international team standards
- Conventional commits format maintained
- If you are unsure of the right English verb, check the pattern table in Section 4
  Common safe verbs: add, remove, fix, update, refactor, extract, prevent, resolve,
  expose, hide, deprecate, migrate, rename, move
```

---

## Section 6 — Adapt to Your Context

### Exercise 1 — Annotate the Bad PR

Below is a weak PR description. Using the patterns from Section 4, annotate what is wrong with each line and write an improved version for a Java Spring Boot service that adds a rate-limiting middleware.

**Original (weak):**
```
Title: rate limit

Description:
Added rate limiting to the API. It was needed because of abuse.
You can configure it in the config file.
It uses Redis.
Let me know if there are issues.
```

**Your task:**
1. Mark each line with ❌ and a note explaining the problem
2. Rewrite the PR using the full structure: title, summary, what changed, why, how to test, notes

**Model answer (reference — attempt before reading):**

```
feat(api): add Redis-backed rate limiting to all public endpoints

## Summary
Implements per-IP rate limiting on all unauthenticated endpoints using a
token bucket algorithm backed by Redis. Addresses abuse incidents reported
in OPS-201 (3 DDoS-style bursts in the last 30 days).

## What changed
- `RateLimitFilter`: new servlet filter applied to `/**` routes
- `RateLimitConfig`: configures bucket size (100 req/min default) via application.yml
- `RedisRateLimitStore`: stores token bucket state with TTL in Redis
- Added `RATE_LIMIT_MAX_REQUESTS` and `RATE_LIMIT_WINDOW_SECONDS` to `.env.example`

## Why
We received three high-volume abuse events in the past 30 days (OPS-201).
All public endpoints were unprotected. The token bucket algorithm was chosen
over fixed window to avoid the "thundering herd" problem at window boundaries.

## How to test
1. Run `docker-compose up` (Redis must be running)
2. Send 101 requests to `GET /api/products` in under 60 seconds
3. The 101st request should return `429 Too Many Requests`
4. Wait 60 seconds — next request should succeed with `200 OK`
5. Run `./mvnw test -Dtest=RateLimitFilterTest`

## Notes
- Authenticated endpoints are excluded from rate limiting (exemption by JWT presence)
- No DB migrations required
- Redis dependency documented in `infrastructure/README.md`

## Breaking changes
None for legitimate API consumers (100 req/min is well above normal usage patterns).
```

---

### Exercise 2 — Rewrite the Commit Messages

Rewrite these 5 commits using conventional commits format and the patterns from Section 4.

| # | Original (weak) | Your rewrite |
|---|---|---|
| 1 | `bug fix` | |
| 2 | `adicionado campo de cpf no cadastro` | |
| 3 | `Fixed tests` | |
| 4 | `refactoring` | |
| 5 | `small adjustments in the payment flow` | |

**Reference answers:**

| # | Original | Improved |
|---|---|---|
| 1 | `bug fix` | `fix(auth): prevent session expiry on concurrent API calls` |
| 2 | `adicionado campo de cpf no cadastro` | `feat(registration): add CPF field to user registration form` |
| 3 | `Fixed tests` | `test(orders): fix flaky timeout in OrderServiceIntegrationTest` |
| 4 | `refactoring` | `refactor(payments): extract fee calculation into FeeCalculatorService` |
| 5 | `small adjustments in the payment flow` | `fix(checkout): correct tax rounding error on international orders` |

---

### Fillable PR Template

Use this template for every PR this week:

```markdown
## Summary
[1–2 sentences: what this PR does and which ticket it addresses]

## What changed
- `[ClassName/filename]`: [what was added/modified/removed]
- `[ClassName/filename]`: [what was added/modified/removed]

## Why
[Root cause or requirement. Link to ticket, metric, or incident if available.]

## How to test
1. [Step — be specific]
2. [Expected result]
3. [Run these tests: `[test command]`]

## Breaking changes
[None / List of breaking changes]

## Notes
[Optional: anything a reviewer should know that doesn't fit above]

## Checklist
- [ ] Tests added or updated
- [ ] No secrets or credentials in code
- [ ] ENV vars documented in `.env.example`
- [ ] No unresolved TODO comments
```

---

## Section 7 — Common Mistakes by Brazilian Devs

### Mistake 1 — Past Tense Instead of Imperative Mood
**Why it happens**: In Portuguese, we describe what we did ("adicionei", "corrigi", "removi") — a narrative register. English commit conventions use the imperative mood, which describes what the commit _does_ when applied.

| ❌ Wrong | ✅ Correct |
|---|---|
| `Fixed the login bug` | `fix(auth): prevent duplicate session on login` |
| `Added new endpoint` | `feat(users): add user search endpoint` |
| `Removed unused import` | `chore: remove unused imports from PaymentService` |

**Rule**: Read your commit subject as: "If applied, this commit will ___." Fill the blank — that's your imperative subject.

---

### Mistake 2 — Translating "Ajustes" and "Correções" Literally
**Why it happens**: "Ajustes" is a catch-all word in Brazilian Portuguese dev culture for minor changes. It has no English equivalent of the same breadth — English commits must be specific.

| ❌ Wrong | ✅ Correct |
|---|---|
| `adjustments` | `fix(ui): correct button alignment on mobile viewport` |
| `corrections` | `fix(api): return 404 instead of 500 for missing resource` |
| `small changes` | `refactor(auth): simplify token validation condition` |

---

### Mistake 3 — Missing Root Cause in PR Descriptions
**Why it happens**: Brazilian devs often assume teammates know the context from Jira or Slack. International reviewers and future engineers do not — the PR must be self-contained.

Always answer: "Why does this problem exist?" not just "What did I do?"

---

### Mistake 4 — Writing PRs as a Personal Status Update
**Why it happens**: Influenced by standup culture — "I did X, I'm going to do Y". PRs are not status reports; they are technical proposals for code changes.

| ❌ Status report style | ✅ Technical proposal style |
|---|---|
| "I added the new payment method because the PM asked for it last week" | "Implements Pix payment method as specified in PAY-88" |
| "I tried to fix the bug but wasn't sure of the approach" | "Fixes session timeout bug; open question on approach — see ## Notes" |

---

### Mistake 5 — Mixing Portuguese and English in the Same Commit
**Why it happens**: Mid-sprint, under pressure, the path of least resistance is your native language. The problem compounds — once a few commits are in Portuguese, more follow.

**Recommendation**: Set a team working agreement. In international teams, all written code artifacts (commits, PRs, comments, variable names) are in English. This is a professional standard, not a preference.

If you are genuinely unsure how to say something in English, write it in Portuguese first, then translate using the pattern table — do not commit the Portuguese version.

---

## Section 8 — Homework

### Analyze Your Own Work
Before the next session, review 3 real PRs or commits from your own recent work:

1. Apply the annotation method from Section 3 to each one
2. For each example, identify:
   - Which patterns from Section 4 were used (if any)
   - Which anti-patterns from Section 5 were present
   - What you would change now
3. Bring your annotated examples to the next session for discussion

---

### Week 4 Homework

**Task 1 — Write 2 complete PR descriptions in English**
- Use the fillable template from Section 6
- Choose 2 real or recent PRs from your work (or simulate realistic ones from your Java/Node projects)
- Both must include: title (conventional commits format), summary, what changed, why, how to test, breaking changes, checklist

**Task 2 — Rewrite your last 10 commit messages in English**
- Open your git log: `git log --oneline -10`
- For each commit, write what the message _should_ have been using conventional commits format
- You do not need to amend the actual commits — write the rewrites in a text file
- Bring the original → improved pairs to the next session

**Self-evaluation checklist for your PR descriptions:**
- [ ] Title uses `type(scope): imperative description` format
- [ ] "Why" section explains root cause, not just what was done
- [ ] "How to test" section has numbered steps with expected outcomes
- [ ] All class/method names referenced are in backticks
- [ ] No Portuguese words
- [ ] No past tense in the title
- [ ] Ticket reference included

---

*End of Lesson 7/24 — Analyzing Great PR Descriptions & Commit Messages*
