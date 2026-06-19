# Error Clinic — Common Mistakes by Brazilian Developers

**Method**: Error Clinic (EC)  
**Duration**: 30 min  
**Level**: Intermediate  
**Focus**: The 15 most common English mistakes Brazilian developers make in tech communication

> **When to use this lesson**: As a standalone review session, before interviews, or when a student repeatedly makes the same errors. This is a high-intensity correction session — no new vocabulary, just fixing what's already broken.

---

## Pre-Lesson Note for the Mentor

This is **not** a vocabulary lesson. The student already knows most of these words and patterns — they just use them incorrectly because of Portuguese interference (false cognates, literal translations, cultural habits).

**Format**:

1. Show the wrong version
2. Student identifies the problem (2-3 seconds of thinking)
3. Student corrects it out loud
4. Mentor confirms + gives the rule

**Pacing**: Fast. Don't let the student overthink. If they can't spot the error in 5 seconds, give a hint and move on.

---

## Section 1 — False Cognates (8 min)

These are words that **look** like Portuguese but mean something completely different in English.

### Error 1: "realize" (meaning fazer/executar)

❌ **Wrong context:**

```
"I realized a new feature for the payment module."
```

**What's wrong?** _(Student answers before reading below)_

<details>
<summary>Answer</summary>

- In Portuguese: `realizar` = to do, to implement, to carry out
- In English: `realize` = to become aware of, to understand
- "I realized a new feature" means "I became aware that a feature exists" — not "I built it"

✅ **Corrected:**

```
"I implemented a new feature for the payment module."
OR: "I built a new feature for the payment module."
```

📖 **Rule to remember:**
`Realizar` → `implement`, `build`, `create`, `develop`, `complete`  
`Realize` → `perceber`, `dar-se conta de`

**Memory trick:** "I realized I should use 'implement' instead of 'realize'."

</details>

---

### Error 2: "actually" (meaning atualmente)

❌ **Wrong context:**

```
"Actually, I'm working on the authentication module."
```

_(Intended meaning: "Currently, I'm working on...")_

**What's wrong?** _(Student answers)_

<details>
<summary>Answer</summary>

- In Portuguese: `atualmente` = currently, at the moment, nowadays
- In English: `actually` = in fact, as a matter of fact (used for contrast/correction)
- Using "actually" here sounds like you're correcting someone

✅ **Corrected:**

```
"Currently, I'm working on the authentication module."
OR: "Right now, I'm working on the authentication module."
OR: "At the moment, I'm working on the authentication module."
```

📖 **Rule to remember:**
`Atualmente` → `currently`, `at the moment`, `right now`, `nowadays`  
`Actually` → `na verdade`, `de fato` (only use when contrasting)

**When "actually" IS correct:**

- "You said the bug was in the frontend, but actually, it's in the API."
- "I thought it was a CSS issue, but actually, it's a JavaScript error."
</details>

---

### Error 3: "pretend" (meaning pretendo/tenho a intenção de)

❌ **Wrong context:**

```
"I pretend to finish this task by Friday."
```

**What's wrong?** _(Student answers)_

<details>
<summary>Answer</summary>

- In Portuguese: `pretendo` = I plan to, I intend to
- In English: `pretend` = to fake, to act as if something is true when it's not
- "I pretend to finish" sounds like you're lying about finishing

✅ **Corrected:**

```
"I plan to finish this task by Friday."
OR: "I intend to finish this task by Friday."
OR: "I'm aiming to finish this task by Friday."
```

📖 **Rule to remember:**
`Pretendo` → `plan to`, `intend to`, `aim to`, `expect to`  
`Pretend` → `fingir`, `fazer de conta`

**When "pretend" IS correct:**

- "Let's pretend this API call always succeeds and handle errors later."
- "The mock object pretends to be a real database."
</details>

---

### Error 4: "assist" (meaning assistir = to watch)

❌ **Wrong context:**

```
"I assisted the tech talk about microservices yesterday."
```

**What's wrong?** _(Student answers)_

<details>
<summary>Answer</summary>

- In Portuguese: `assistir` (a algo) = to watch, to attend
- In English: `assist` = to help, to support
- "I assisted the talk" means "I helped organize the talk" — not "I watched it"

✅ **Corrected:**

```
"I attended the tech talk about microservices yesterday."
OR: "I watched the tech talk about microservices yesterday."
```

📖 **Rule to remember:**
`Assistir (a algo)` → `attend`, `watch`, `go to`  
`Assist` → `ajudar`, `dar suporte`

**When "assist" IS correct:**

- "Can you assist me with debugging this issue?" (help me)
- "The senior developer assisted the junior team with the code review."
</details>

---

### Error 5: "push" (meaning puxar/buscar)

❌ **Wrong context:**

```
"I need to push the latest changes from the main branch."
```

_(Intended meaning: "I need to **pull** the changes")_

**What's wrong?** _(Student answers)_

<details>
<summary>Answer</summary>

- In Portuguese Git: sometimes people confuse the direction
- In English: `push` = send your local changes TO the remote server
- In English: `pull` = get changes FROM the remote server to your local machine
- The sentence says "push... from main" which is backwards

✅ **Corrected:**

```
"I need to pull the latest changes from the main branch."
```

📖 **Rule to remember:**
`Push` = empurrar para fora (local → remote)  
`Pull` = puxar para dentro (remote → local)

**Memory trick:**

- PUSH = **P**ut **U**p (your code) **S**omewhere **H**igher (to the server)
- PULL = bring it to you (like pulling a rope toward yourself)
</details>

---

## Section 2 — Literal Translations That Don't Work (7 min)

These phrases are grammatically correct in Portuguese but sound awkward or wrong in English.

### Error 6: "in the moment that" / "on the moment that"

❌ **Wrong:**

```
"In the moment that the user clicks the button, the API is called."
```

**What's wrong?** _(Student answers)_

<details>
<summary>Answer</summary>

- This is a literal translation of "no momento que"
- In English, it sounds overly formal and unnatural
- Native speakers use simpler words

✅ **Corrected:**

```
"When the user clicks the button, the API is called."
```

📖 **Rule to remember:**
`No momento que` → `when`, `as soon as`  
NOT: `in the moment that`, `on the moment that`

</details>

---

### Error 7: "Do the merge of" / "Make the test of"

❌ **Wrong:**

```
"I need to do the merge of this branch."
"Can you make the test of this endpoint?"
```

**What's wrong?** _(Student answers)_

<details>
<summary>Answer</summary>

- Literal translation of "fazer o merge" / "fazer o teste"
- In English, many actions use the verb directly, not "do/make + the + noun"
- Sounds wordy and non-native

✅ **Corrected:**

```
"I need to merge this branch."
"Can you test this endpoint?"
```

📖 **Rule to remember:**
In tech English, use the verb directly:

- `fazer o merge` → `merge`
- `fazer o deploy` → `deploy`
- `fazer o teste` → `test`
- `fazer o commit` → `commit`

**Pattern:** verb + object (no "do/make the" in between)

</details>

---

### Error 8: "I have X years" (instead of "I've been doing X for Y years")

❌ **Wrong:**

```
"I have 5 years working with Java."
```

**What's wrong?** _(Student answers)_

<details>
<summary>Answer</summary>

- Literal translation of "tenho 5 anos trabalhando"
- In English, you need "I've been working" (present perfect continuous) or "I have 5 years of experience"
- "I have 5 years working" is incomplete

✅ **Corrected:**

```
"I've been working with Java for 5 years."
OR: "I have 5 years of experience with Java."
```

📖 **Rule to remember:**
`Tenho X anos fazendo Y` → `I've been doing Y for X years`  
OR → `I have X years of experience with/in Y`

</details>

---

### Error 9: "Have X years old" (instead of "be X years old")

❌ **Wrong:**

```
"This codebase has 10 years old."
```

**What's wrong?** _(Student answers)_

<details>
<summary>Answer</summary>

- Literal translation of "tem 10 anos (de idade)"
- In English, use `is` for age, not `has`

✅ **Corrected:**

```
"This codebase is 10 years old."
```

📖 **Rule to remember:**
Age uses `BE`, not `HAVE`:

- "I am 30 years old" (NOT "I have 30 years old")
- "The project is 5 years old" (NOT "has 5 years old")
</details>

---

### Error 10: "In case of success/error"

❌ **Wrong:**

```
"In case of success, return status 200."
```

**What's wrong?** _(Student answers)_

<details>
<summary>Answer</summary>

- Literal translation of "em caso de sucesso"
- Grammatically correct, but sounds overly formal in code/documentation
- Native speakers use simpler phrases

✅ **Corrected:**

```
"If successful, return status 200."
OR: "On success, return status 200."
```

📖 **Rule to remember:**
`Em caso de` → `if`, `on`, `when`

- `In case of error` → `If an error occurs` / `On error`
- `In case of success` → `If successful` / `On success`
</details>

---

## Section 3 — Grammar Patterns (7 min)

### Error 11: Wrong article usage with tech terms

❌ **Wrong:**

```
"I'm refactoring the UserService to improve the code quality."
```

**What's wrong?** _(Student answers)_

<details>
<summary>Answer</summary>

- Class names, service names, and method names are **proper nouns** in code
- They don't take articles in most contexts
- `the UserService` sounds like you're referring to it as a generic concept

✅ **Corrected:**

```
"I'm refactoring UserService to improve code quality."
```

📖 **Rule to remember:**
Code elements (classes, services, methods) = proper nouns = **no article**:

- `UserService` (NOT `the UserService`)
- `OrderRepository` (NOT `the OrderRepository`)
- `AuthController` (NOT `the AuthController`)

**Exception:** When referring to the concept generically:

- "The user service handles authentication." (the service as a concept)
- "UserService is throwing an error." (the specific class)
</details>

---

### Error 12: Gerund vs. infinitive after "to"

❌ **Wrong:**

```
"I need to updating the database schema."
"We want to refactoring this module."
```

**What's wrong?** _(Student answers)_

<details>
<summary>Answer</summary>

- After `to`, always use the **base form** of the verb (infinitive), not `-ing`
- This is a common mistake when typing quickly

✅ **Corrected:**

```
"I need to update the database schema."
"We want to refactor this module."
```

📖 **Rule to remember:**
`to` + **base verb** (never `to` + `-ing`)

- `need to update` ✅ / `need to updating` ❌
- `plan to refactor` ✅ / `plan to refactoring` ❌
</details>

---

### Error 13: "More better" / "more faster"

❌ **Wrong:**

```
"This algorithm is more faster than the old one."
"The new approach is more better."
```

**What's wrong?** _(Student answers)_

<details>
<summary>Answer</summary>

- Can't use `more` + comparative form (`-er`)
- It's either `more [adjective]` OR `[adjective]-er`, not both

✅ **Corrected:**

```
"This algorithm is faster than the old one."
"The new approach is better."
```

📖 **Rule to remember:**
Short adjectives (1 syllable): add `-er`

- `fast → faster` (NOT `more faster`)
- `slow → slower` (NOT `more slower`)

Irregular:

- `good → better` (NOT `more better` or `more good`)
- `bad → worse` (NOT `more bad`)

Long adjectives (3+ syllables): use `more`

- `efficient → more efficient` (NOT `efficienter`)
</details>

---

## Section 4 — Cultural/Professional Communication (8 min)

### Error 14: Excessive hedging with "I think" / "maybe" / "I'm not sure"

❌ **Wrong:**

```
"I think... maybe... this is probably like... I'm not sure, but I think maybe 3 story points?"
```

**What's wrong?** _(Student answers)_

<details>
<summary>Answer</summary>

- `Eu acho` in Portuguese is conversational filler
- In English, excessive `I think` signals uncertainty and lack of confidence
- Makes you sound junior even if you're senior

✅ **Corrected:**

```
"I'd estimate this at 3 story points based on similar work we did last sprint."
```

📖 **Rule to remember:**
Use `I think` ONCE if you're genuinely uncertain, then provide reasoning:

- ❌ "I think, maybe, I'm not sure, but I think..."
- ✅ "I think this is a 3, but I'd need to verify the database schema first."

Replace with:

- `I'd estimate` (for estimates)
- `Based on my experience` (for opinions)
- `In my view` (for subjective takes)
</details>

---

### Error 15: Not completing "It depends"

❌ **Wrong:**

```
PM: How long will this take?
Dev: It depends.
PM: ...on what?
[awkward silence]
```

**What's wrong?** _(Student answers)_

<details>
<summary>Answer</summary>

- In Portuguese, `"Depende"` is a complete answer
- In English, you must explain **what** it depends on
- Leaving it incomplete forces the other person to ask a follow-up

✅ **Corrected:**

```
PM: How long will this take?
Dev: That depends on whether the API is already deployed. If yes, 3 days. If not, add 2 more days for DevOps.
```

📖 **Rule to remember:**
`It depends` is the **start** of a sentence, not the end:

- "That depends on [condition]."
- "It depends on whether [X]. If [Y], then [Z]."

Never leave it hanging.

</details>

---

## Section 5 — Lightning Round (Rapid-Fire Correction) (5 min total)

**Mentor reads the wrong sentence. Student corrects immediately. 3 seconds max per item.**

| #   | ❌ Wrong                                                     | ✅ Correct                                                             |
| --- | ------------------------------------------------------------ | ---------------------------------------------------------------------- |
| 1   | "I realized a new API endpoint."                             | "I implemented a new API endpoint."                                    |
| 2   | "Actually, I'm working on this feature." (meaning currently) | "Currently, I'm working on this feature."                              |
| 3   | "I pretend to finish this by Friday."                        | "I plan to finish this by Friday."                                     |
| 4   | "I assisted the meeting yesterday."                          | "I attended the meeting yesterday."                                    |
| 5   | "I need to push the changes from main." (meaning pull)       | "I need to pull the changes from main."                                |
| 6   | "In the moment that the user logs in..."                     | "When the user logs in..."                                             |
| 7   | "I need to do the merge of this branch."                     | "I need to merge this branch."                                         |
| 8   | "I have 5 years working with React."                         | "I've been working with React for 5 years."                            |
| 9   | "This project has 3 years old."                              | "This project is 3 years old."                                         |
| 10  | "In case of error, log the message."                         | "If an error occurs, log the message." OR "On error, log the message." |
| 11  | "I'm refactoring the UserService."                           | "I'm refactoring UserService."                                         |
| 12  | "I need to updating the schema."                             | "I need to update the schema."                                         |
| 13  | "This is more better than before."                           | "This is better than before."                                          |
| 14  | "I think maybe it's probably like..."                        | "I'd estimate this at X because..."                                    |
| 15  | "It depends." [stops talking]                                | "That depends on [X]. If [Y], then [Z]."                               |

---

## Section 6 — Homework (Optional)

### Task 1: Self-Audit (15 min)

Go through your last 10 Slack messages or PR comments. Find 3 places where you made one of these 15 errors. Rewrite them correctly.

### Task 2: Create Your Personal "Never Again" List

Write down the 3 errors from this lesson that YOU make most often. Keep this list visible (sticky note on monitor, phone wallpaper, etc.) for 2 weeks.

### Task 3: Lightning Drill Recording

Record yourself (audio) reading the "Correct" column from the Lightning Round table. Listen back. Does it sound natural? If not, repeat until it flows.

---

## Mentor's Quick Reference Card

**Print or keep visible during the lesson:**

| Portuguese           | ❌ False Friend      | ✅ Correct English                  |
| -------------------- | -------------------- | ----------------------------------- |
| realizar             | realize              | implement, build, create            |
| atualmente           | actually             | currently, right now, at the moment |
| pretendo             | pretend              | plan to, intend to, aim to          |
| assistir (a algo)    | assist               | attend, watch                       |
| no momento que       | in the moment that   | when, as soon as                    |
| fazer o merge        | do the merge of      | merge                               |
| tenho X anos fazendo | I have X years doing | I've been doing for X years         |
| tem X anos (idade)   | has X years old      | is X years old                      |
| em caso de           | in case of           | if, on, when                        |
| depende              | it depends [stops]   | that depends on [X]                 |

---

**End of Lesson Plan**
