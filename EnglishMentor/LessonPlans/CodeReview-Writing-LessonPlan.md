# Writing Code Review Comments — Writing Practice Lesson Plan
**Method**: Produção Escrita (PE)  
**Week**: 3 | **Month**: 1 | **Lesson**: 6/24  
**Level**: Intermediate | **Duration**: 45–60 min  
**Text type**: Code Review Comments

---

## Section 1 — Context of the Writing Task (5 min)

Code review is one of the most frequent written interactions in a developer's daily work. Whether you're reviewing a colleague's Pull Request on GitHub, GitLab, or Bitbucket, or responding to feedback on your own code, the quality of your comments directly impacts:

**Career impact:**
- **Team collaboration**: Clear, constructive feedback builds trust and speeds up development cycles
- **Technical leadership**: Good reviewers are recognized and promoted to senior/lead positions
- **Remote work opportunities**: International teams rely heavily on async written communication
- **Open source contributions**: Professional review comments open doors to major projects

**Consequences of poor code review writing:**
- ❌ Vague comments (`"fix this"`) lead to back-and-forth clarification cycles
- ❌ Overly harsh tone (`"This is terrible"`) damages team relationships and creates defensive responses
- ❌ Missing context causes confusion and delayed merges
- ❌ Unclear approval status wastes time in meetings asking "Is this approved or not?"
- ❌ Unprofessional language harms your reputation in distributed teams and open source

In this lesson, you'll practice writing the 5 most common types of code review comments used in real-world software development.

---

## Section 2 — Anatomy of Code Review Comments (10 min)

Code review comments follow predictable patterns based on their intent. Understanding the structure helps you write clear, actionable feedback.

### Structure by Comment Type:

#### Type 1: Approval Comment
```
[POSITIVE ACKNOWLEDGMENT] → recognizes the work quality
↓
[SPECIFIC STRENGTHS] → mentions what was done well
↓
[APPROVAL MARKER] → explicitly approves the PR
```

**Fillable template:**
```
This looks [quality adjective]. I particularly like [specific aspect].
[Optional: minor suggestion]
Approving this now / LGTM!
```

**Example with annotations:**
```
"This refactoring looks solid. I particularly like how you extracted 
the validation logic into separate functions — much easier to test now.
One small thing: consider adding a JSDoc comment to `validateEmail()` 
to document the regex pattern you're using.
Approving this now!"

→ Positive tone set immediately
→ Specific element praised (extraction + testability)
→ Minor suggestion framed as "consider"
→ Clear approval stated
```

---

#### Type 2: Suggestion Comment
```
[CONTEXT ACKNOWLEDGMENT] → shows you understand the current approach
↓
[SUGGESTION INTRODUCTION] → frames the alternative
↓
[EXPLANATION OF BENEFIT] → explains why it might be better
↓
[NON-BLOCKING SIGNAL] → indicates this is optional
```

**Fillable template:**
```
I see you're using [current approach]. Have you considered [alternative]?
This could [benefit], but not a blocker if you prefer the current way.
```

**Example with annotations:**
```
"I see you're using a for loop to filter the active users. Have you 
considered using `users.filter(u => u.isActive)` instead? This would 
be more idiomatic in JavaScript and slightly more readable, but not 
a blocker if you prefer the explicit loop for clarity."

→ Acknowledges current approach without criticism
→ Offers alternative with specific code
→ Explains benefit (idiomaticity + readability)
→ Explicitly non-blocking
```

---

#### Type 3: Change Request Comment
```
[ISSUE IDENTIFICATION] → states the problem clearly
↓
[IMPACT EXPLANATION] → explains why this matters
↓
[SPECIFIC ACTION NEEDED] → tells exactly what to change
↓
[BLOCKING SIGNAL] → indicates this must be addressed
```

**Fillable template:**
```
[Issue description]. This [impact/risk]. Could you [specific action]?
This needs to be addressed before merge.
```

**Example with annotations:**
```
"The password is being logged in line 47. This creates a security 
risk since our logs are stored in plaintext and accessible to the 
ops team. Could you remove that console.log or at least mask the 
password value? This needs to be addressed before merge."

→ Precise line number + issue
→ Explains security risk clearly
→ Offers two concrete solutions
→ Explicitly blocking
```

---

#### Type 4: Praise Comment
```
[SPECIFIC POSITIVE OBSERVATION] → identifies what impressed you
↓
[IMPACT/VALUE RECOGNITION] → explains why it matters
↓
[OPTIONAL: LEARNING NOTE] → may indicate you learned something
```

**Fillable template:**
```
Great [specific thing]! This [positive impact]. [Optional: I didn't know about X.]
```

**Example with annotations:**
```
"Great use of the Builder pattern here! This makes the notification 
configuration much more flexible and the code is self-documenting. 
I didn't know we could chain methods like this in TypeScript — 
learned something new today."

→ Specific pattern named
→ Benefits identified (flexibility + readability)
→ Personal learning acknowledged (builds rapport)
```

---

#### Type 5: Clarifying Question
```
[WHAT YOU UNDERSTOOD] → shows you read the code
↓
[SPECIFIC QUESTION] → asks about unclear aspect
↓
[WHY YOU'RE ASKING] → provides context for the question
```

**Fillable template:**
```
I see [what you observed]. Could you clarify [specific question]?
I'm asking because [your concern/context].
```

**Example with annotations:**
```
"I see you're caching the API response for 5 minutes in Redis. Could 
you clarify if this cache is per-user or shared across all users? I'm 
asking because if it's shared, we might accidentally expose user A's 
data to user B."

→ Shows careful reading (5 min + Redis detail)
→ Specific technical question
→ Explains the security concern motivating the question
```

---

## Section 3 — Weak → Strong Examples (15 min)

### Comparison 1: Approval Comment

❌ **Weak version:**
```
"ok looks good"
```

**Identified problems:**
- No capitalization or punctuation (unprofessional)
- Doesn't specify what looked good (no learning for the author)
- Unclear if this is actual approval or just acknowledgment
- Misses opportunity to reinforce good practices

✅ **Strong version:**
```
"This looks great! I appreciate how you added integration tests for 
all the edge cases — that'll save us from bugs in production. The 
error messages are also much clearer now. LGTM!"
```

**What improved:**
- Professional tone with proper punctuation
- Specific praise (integration tests, edge cases, error messages)
- Clear approval signal (LGTM)
- Reinforces what the author should continue doing

---

### Comparison 2: Change Request Comment

❌ **Weak version:**
```
"This doesn't work. Fix it."
```

**Identified problems:**
- Hostile tone that creates defensive responses
- No explanation of what's broken or why
- No guidance on how to fix it
- Wastes time requiring clarification rounds

✅ **Strong version:**
```
"The `calculateDiscount()` function will throw an error when the cart 
is empty because you're accessing `items[0]` without checking the array 
length first. Could you add a guard clause that returns 0 if the cart 
is empty? This needs to be fixed before merge since it'll crash the 
checkout page."
```

**What improved:**
- Identifies specific function and line of code
- Explains the exact problem (array access without check)
- Provides concrete solution (guard clause + return 0)
- Explains business impact (checkout page crash)
- Professional but firm blocking signal

---

## Section 4 — Vocabulary & Phrases for Code Review Comments

| Phrase | When to use | Example | Alternative |
|--------|-------------|---------|-------------|
| **LGTM** (Looks Good To Me) | Quick approval | "Fixed all my concerns. LGTM!" | "Approving this now" |
| **Nit:** / **Nitpick:** | Very minor suggestion | "Nit: could rename `data` to `userData`?" | "Minor suggestion:" |
| **Blocker** / **Non-blocker** | Signal urgency level | "This is a blocker for production" | "This must be fixed" / "Not urgent" |
| **Have you considered...?** | Suggest alternative approach | "Have you considered using async/await?" | "What about...?" / "An alternative could be..." |
| **Could you clarify...?** | Ask for explanation | "Could you clarify why we need two loops?" | "I'm not sure I understand..." |
| **I'm concerned that...** | Raise potential issue | "I'm concerned that this query will be slow" | "This might cause..." |
| **This makes sense if...** | Conditional approval | "This makes sense if we're sure the array isn't empty" | "This works assuming..." |
| **For consistency with...** | Reference codebase patterns | "For consistency with our auth module..." | "Following the pattern we use in..." |
| **Good catch!** / **Nice find!** | Praise attention to detail | "Good catch on the memory leak!" | "Great observation" / "Well spotted" |
| **I learned something new** | Acknowledge learning | "I learned something new about TypeScript generics here!" | "I didn't know about this" |
| **Per our discussion in #123** | Reference related context | "Per our discussion in issue #123, we should use Redis" | "As mentioned in..." |
| **Breaking change:** | Signal API/contract changes | "Breaking change: this removes the old endpoint" | "This will break backward compatibility" |

---

## Section 5 — Main Exercise — Free Production (20 min)

You're a senior developer at **Stripe** reviewing PRs for the payment processing service that handles 2 million transactions per day. Today you need to review a PR from a mid-level colleague who implemented a new feature: **automatic retry logic for failed payment attempts**.

### The Pull Request Context:

**Title:** "Add exponential backoff retry for failed charges"  
**Description:** The PR adds retry logic that attempts failed charges up to 3 times with increasing delays (1s, 2s, 4s) before marking them as permanently failed.

**Code changes you're reviewing:**
```javascript
// src/payments/retryHandler.js

async function processCharge(chargeData) {
  let attempts = 0;
  const maxAttempts = 3;
  
  while (attempts < maxAttempts) {
    try {
      const result = await stripe.charges.create(chargeData);
      console.log('Charge successful:', result.id);
      return result;
    } catch (error) {
      attempts++;
      console.log(`Attempt ${attempts} failed:`, error.message);
      
      if (attempts < maxAttempts) {
        const delay = Math.pow(2, attempts - 1) * 1000;
        await sleep(delay);
      }
    }
  }
  
  throw new Error('Charge failed after 3 attempts');
}
```

**Your observations:**
- The exponential backoff logic is mathematically correct
- The code doesn't handle network timeouts (could hang forever)
- Sensitive payment data (card numbers) might be in the logs
- The hardcoded retry count should probably be configurable
- The implementation is clean and easy to understand

### Your Task:

Write **5 different code review comments** for this PR:

1. **One approval comment** (assume the security issues were already fixed in an update)
2. **One suggestion comment** about making the retry count configurable
3. **One change request comment** about the logging security issue
4. **One praise comment** about something genuinely well done
5. **One clarifying question** about error handling strategy

**Write your comments below:**

```
[Your comment 1 - Approval]




[Your comment 2 - Suggestion]




[Your comment 3 - Change Request]




[Your comment 4 - Praise]




[Your comment 5 - Question]



```

---

### Model Answers (Review After Your Attempt):

#### Comment 1 — Approval
```
"This looks solid now that the logging issues are fixed. I really appreciate 
the clean implementation of exponential backoff — the math is correct and the 
code is easy to follow. The error handling is appropriate for our use case. 
One minor thing: we might want to emit metrics on retry counts to DataDog for 
monitoring, but that can be a follow-up PR. Approving this now!"

✓ Acknowledges the fix (logging issues)
✓ Specific praise (exponential backoff implementation)
✓ Suggests future improvement without blocking
✓ Clear approval signal
```

#### Comment 2 — Suggestion
```
"I see you're using a hardcoded `maxAttempts = 3`. Have you considered making 
this configurable through an environment variable or config file? This would 
let us adjust retry behavior in production without deploying new code, which 
could be useful if we see increased API errors. Not a blocker though — the 
current value seems reasonable for our traffic."

✓ Acknowledges current approach
✓ Suggests alternative with rationale
✓ Explains operational benefit
✓ Non-blocking signal
```

#### Comment 3 — Change Request
```
"The console.log on line 8 could potentially log sensitive payment data if 
`chargeData` contains card numbers. This violates our PCI compliance 
requirements and could expose customer data in our log aggregation system. 
Could you either remove these logs or ensure you're only logging the charge ID 
and error type? This needs to be addressed before merge."

✓ Specific line reference
✓ Clear security risk explained
✓ Mentions compliance requirement
✓ Offers two solutions
✓ Blocking signal
```

#### Comment 4 — Praise
```
"Great use of exponential backoff here! The delay calculation 
`Math.pow(2, attempts - 1) * 1000` is exactly the right approach for 
preventing thundering herd problems when the Stripe API is experiencing 
issues. This will make our system much more resilient during outages."

✓ Names the specific technique
✓ Shows understanding of the math
✓ Explains the system-level benefit
✓ Genuine technical appreciation
```

#### Comment 5 — Question
```
"I see you're throwing an error after 3 failed attempts. Could you clarify 
what happens to the customer's purchase at that point? I'm asking because we 
need to make sure we're either sending them a proper error message or 
enqueueing the charge for manual review rather than silently failing."

✓ Shows careful reading (3 attempts detail)
✓ Specific question about error flow
✓ Explains business concern (customer experience)
```

---

## Section 6 — Self-Review Checklist

Before posting your code review comment, verify:

- [ ] **Is my tone constructive rather than critical?** (Focus on the code, not the person)
- [ ] **Did I explain WHY something matters, not just WHAT to change?** (Impact/risk/benefit)
- [ ] **Is it clear whether this is blocking or non-blocking?** (Approval, suggestion, or required change)
- [ ] **Did I provide specific line numbers or function names?** (No vague "the function" references)
- [ ] **If I'm requesting changes, did I offer a concrete solution?** (Not just "fix this")
- [ ] **Did I use proper punctuation and capitalization?** (Professional appearance)
- [ ] **If I'm approving, did I mention specific strengths?** (Reinforces good practices)
- [ ] **Did I avoid jargon the author might not know?** (Or explained it if necessary)
- [ ] **Would I want to receive this comment if roles were reversed?** (Empathy check)
- [ ] **Did I reference relevant docs/issues/PRs for context?** (Helps future readers)

---

## Section 7 — Error Patterns in Code Review Comments

### Common mistakes Brazilian developers make when writing code reviews:

#### Error 1: Excessive formality or stiffness
**Problem:** Using overly formal language that sounds robotic
```
❌ "I would like to kindly request that you consider the possibility of..."
✅ "Could you add error handling here?"
```
**Why this happens:** Brazilian Portuguese professional writing tends to be formal. English dev culture is more direct.

---

#### Error 2: Missing the "why" behind requests
**Problem:** Telling what to change without explaining the impact
```
❌ "Change this to async/await"
✅ "Could you change this to async/await? The nested .then() chains are 
    harder to debug when errors occur, and async/await will make the 
    stack traces clearer."
```
**Why this happens:** In Portuguese we often assume shared context. In distributed teams, you must be explicit.

---

#### Error 3: Ambiguous approval status
**Problem:** Positive comment that doesn't clearly approve or block
```
❌ "This is good" [What should the author do? Merge? Wait? Change something?]
✅ "This looks good! LGTM, feel free to merge."
✅ "This looks good overall. Once you fix the null check, you can merge."
```
**Why this happens:** Being indirect to avoid seeming authoritative. In English dev culture, clear status is valued.

---

#### Error 4: Translating Portuguese expressions literally
**Problem:** Using direct translations that don't work in English
```
❌ "This is more or less correct" (literal from "mais ou menos")
✅ "This mostly works, but there's an edge case with empty arrays"

❌ "Just a detail" (literal from "só um detalhe")
✅ "Minor suggestion:" or "Nit:"

❌ "I have a doubt" (literal from "tenho uma dúvida")
✅ "I have a question" or "Could you clarify...?"
```

---

#### Error 5: Overly apologetic or self-deprecating tone
**Problem:** Undermining your own valid technical feedback
```
❌ "I'm probably wrong, but maybe this could be a problem?"
✅ "This could cause an issue when the API returns null. Could you add a null check?"

❌ "Sorry to bother you, but I think maybe..."
✅ "Could you clarify the error handling strategy here?"
```
**Why this happens:** Cultural tendency to soften opinions. In code review, clear technical concerns should be stated confidently.

---

## Section 8 — Homework

**Before the next lesson, complete the following writing exercises:**

### Week 3 Homework:
**Escrever 5 comentários de code review em inglês (aprovação, sugestão, pedido de mudança, elogio, pergunta).**

### Specific Practice Tasks:

#### Task 1: Write an approval comment
Review this scenario and write your approval comment:
- You're reviewing a PR that refactors database queries to use connection pooling
- The author added comprehensive unit tests
- Performance improved by 40% in staging tests
- There's one minor typo in a comment, but it's not worth blocking for

**Write your approval comment:**
```
[Your comment here]
```

---

#### Task 2: Write a suggestion comment
Review this scenario and write your suggestion:
- A colleague implemented form validation using manual if/else checks
- The logic works but is verbose (50 lines)
- Your team has a validation library (Yup) that could reduce this to 10 lines
- The PR is already approved by someone else, so this is optional

**Write your suggestion comment:**
```
[Your comment here]
```

---

#### Task 3: Write a change request comment
Review this scenario and write your change request:
- The code fetches user data from an API but doesn't handle 404 errors
- When a user doesn't exist, the app crashes instead of showing an error message
- This will affect the profile page used by 50k daily active users
- The fix is straightforward: add a try-catch and return null

**Write your change request comment:**
```
[Your comment here]
```

---

#### Task 4: Write a praise comment
Review this scenario and write your praise:
- A junior developer implemented a complex recursive algorithm for tree traversal
- The code includes excellent comments explaining each step
- They added property-based tests using fast-check library (advanced technique)
- You genuinely learned something from reading this implementation

**Write your praise comment:**
```
[Your comment here]
```

---

#### Task 5: Write a clarifying question
Review this scenario and write your question:
- The PR adds a 10-second timeout to all database queries
- You're concerned this might be too short for analytics queries
- You're not sure if this applies to read-only queries or all queries
- You want to understand the reasoning before approving

**Write your clarifying question:**
```
[Your comment here]
```

---

### Submission Instructions:
1. Write all 5 comments in English
2. Use the structures learned in this lesson
3. Apply the self-review checklist to each comment
4. Bring your comments to the next lesson for peer review

**Self-assessment questions for each comment:**
- Is the tone professional and constructive?
- Is the intent clear (approve/suggest/block/praise/question)?
- Did I include specific technical details?
- Would I want to receive this comment?

---

**End of Lesson 6 — Week 3**  
**Next lesson:** Slack Communication Basics (Week 4, Lesson 7)