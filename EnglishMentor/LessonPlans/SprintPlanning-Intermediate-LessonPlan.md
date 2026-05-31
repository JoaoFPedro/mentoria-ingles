# Sprint Planning — Discussing Tasks & Estimating — Lesson Plan

**Method**: Lesson Tradicional (LT)  
**Week**: 5 | **Month**: 2 | **Lesson**: 9/24  
**Level**: Intermediate | **Duration**: 45–60 min  
**Month objective**: O aluno consegue participar ativamente de sprint plannings, retros e discussões técnicas, incluindo discordar educadamente e propor soluções.  
**Prerequisites**: Month 1 completed (standups, Slack, code reviews, PRs)

---

## Section 1 — Warm-up (5 min)

### Discussion Questions
1. **What's the most challenging part of sprint planning meetings for you right now?**  
   _(Focus: identifying current difficulties with English in planning contexts)_

2. **How do you currently explain to your team when a task looks more complex than expected?**  
   _(Focus: activating prior knowledge about technical discussions)_

### Quick Assessment
Responda rapidamente (mental ou oralmente) para avaliar seu conhecimento prévio:

1. Como você diz "story points" em português? E como explica o que são?
2. Você consegue explicar em inglês por que uma tarefa pode ser mais difícil do que parece?
3. Já participou de alguma reunião onde precisou estimar o tempo de uma tarefa em inglês?
4. Conhece expressões para sugerir alternativas educadamente durante discussões técnicas?
5. Sabe a diferença entre "scope", "effort", e "complexity"?

---

## Section 2 — Core Vocabulary (15 min)

### Essential Sprint Planning Terms

| Term | IPA | PT-BR | Real Dev Context Example |
|------|-----|-------|--------------------------|
| **story points** | /ˈstɔːri pɔɪnts/ | pontos de história | "This feature is at least 8 story points because it involves three services." |
| **estimation** | /ˌɛstɪˈmeɪʃən/ | estimativa | "My estimation is that this will take about two days of focused work." |
| **complexity** | /kəmˈplɛksɪti/ | complexidade | "The complexity here comes from the legacy code we need to integrate with." |
| **scope** | /skoʊp/ | escopo | "We should clarify the scope before estimating this task." |
| **effort** | /ˈɛfərt/ | esforço | "The effort required is high because we need to refactor the authentication layer." |
| **risk** | /rɪsk/ | risco | "There's a risk that the third-party API might not support our use case." |
| **dependency** | /dɪˈpɛndənsi/ | dependência | "This task has a dependency on the database migration finishing first." |
| **blocker** | /ˈblɑːkər/ | impedimento | "The missing API documentation is a potential blocker for this sprint." |
| **capacity** | /kəˈpæsɪti/ | capacidade | "Our team capacity is lower this sprint because two people are on vacation." |
| **velocity** | /vəˈlɑːsɪti/ | velocidade | "Based on our velocity from last sprint, we can commit to 30 points." |
| **spike** | /spaɪk/ | spike (investigação técnica) | "We should do a spike to understand the authentication flow before estimating." |
| **acceptance criteria** | /əkˈsɛptəns kraɪˈtɪriə/ | critérios de aceite | "Can you clarify the acceptance criteria for this user story?" |

### Collocations & Key Phrases

| Phrase | Meaning | Usage Example |
|--------|---------|---------------|
| **"break down the task"** | dividir a tarefa em partes menores | "We should break down this epic into smaller, estimable tasks." |
| **"factor in [something]"** | considerar algo, levar em conta | "We need to factor in the time for code review and testing." |
| **"account for [something]"** | considerar, incluir na conta | "Did we account for the deployment time in our estimation?" |
| **"edge cases"** | casos extremos/limítrofes | "We might be underestimating because we haven't considered all the edge cases." |
| **"ballpark estimate"** | estimativa aproximada | "Can you give me a ballpark estimate before we dive into details?" |
| **"push back on [something]"** | questionar, contestar educadamente | "I'd like to push back on that estimate—I think we're missing some complexity." |

---

## Section 3 — Grammar & Communication Patterns (15 min)

### Main Pattern: Expressing Estimation with Reasoning

**Formula**: `[Estimation statement] + because/since/as + [reasoning]`

**Purpose**: Justificar estimativas de forma clara e profissional.

**Examples**:
- "I'd estimate this at **5 points** **because** we need to refactor the payment service first."
- "This looks like **3 days of work since** the API is already documented and stable."
- "I'd say **8 points as** we haven't worked with this third-party library before."

**Code Analogy**:
```javascript
function estimateTask(task) {
  const estimate = calculatePoints(task);
  const reasoning = analyzeComplexity(task);
  return `${estimate} because ${reasoning}`;
}
```

### Sub-Pattern 1: Highlighting Risks & Dependencies

**Formula**: `There's a risk/dependency that + [potential issue]`

**Examples**:
- "**There's a risk that** the API rate limits might block us during testing."
- "**There's a dependency on** the design team finishing the mockups first."
- "**One risk is that** we don't have access to the staging environment yet."

### Sub-Pattern 2: Asking Clarifying Questions

**Formula**: `Could you clarify + [specific aspect]? / What about + [concern]?`

**Examples**:
- "**Could you clarify** whether this needs to work on mobile as well?"
- "**What about** backwards compatibility with the old API version?"
- "**Just to confirm**, does this include writing unit tests?"

### Sub-Pattern 3: Suggesting Alternatives Diplomatically

**Formula**: `What if we + [alternative]? / Maybe we could + [suggestion]`

**Examples**:
- "**What if we** split this into two separate tasks for different sprints?"
- "**Maybe we could** do a spike first to reduce the uncertainty?"
- "**Would it make sense to** tackle the backend part this sprint and the frontend next sprint?"

### Sub-Pattern 4: Expressing Uncertainty & Hedging

**Formula**: `I think/I'd say + [estimate] + but + [caveat]`

**Purpose**: Demonstrar que você está considerando incertezas de forma profissional.

**Examples**:
- "**I think** this is about 5 points, **but** we might need to revisit after the spike."
- "**I'd say** 3 days, **but** that assumes we don't hit any issues with the deployment pipeline."
- "**My gut feeling is** 8 points, **but** I could be off if the legacy code is messier than expected."

---

## Section 4 — Real-World Examples (10 min)

### Example 1: Sprint Planning Discussion — Estimating a Complex Feature

**Context**: Team discussing a new authentication feature during sprint planning.

**Dialogue**:

> **Product Owner**: "Next up is the OAuth integration. Any initial thoughts on the effort?"
> 
> **Developer 1**: "**I'd ballpark this at 13 points.** The OAuth flow itself is standard, **but** we need to **factor in** the migration of existing users."
> 
> **Developer 2**: "**Could you clarify** if we need to support both Google and GitHub, or just Google for now?"
> 
> **Product Owner**: "Just Google for this sprint."
> 
> **Developer 2**: "Okay, that helps. **But there's a dependency on** the security audit being complete, right?"
> 
> **Tech Lead**: "Good point. **What if we** do the implementation this sprint and plan the migration for the next one? That way we can **break down** the risk."
> 
> **Developer 1**: "That makes sense. So maybe **8 points for the OAuth implementation**, and we create a separate task for the migration?"
> 
> **Team**: "Agreed."

**What works here**:
- ✅ Developer 1 gives estimate with reasoning ("but we need to factor in...")
- ✅ Developer 2 asks for clarification politely
- ✅ Developer 2 identifies a dependency proactively
- ✅ Tech Lead suggests an alternative diplomatically ("What if we...")
- ✅ Team collaborates to break down the task

---

### Example 2: Challenging an Underestimate

**Context**: Junior developer has estimated a task, but senior sees complexity being missed.

**Dialogue**:

> **Junior Dev**: "I think this API endpoint is pretty straightforward, so **I'd estimate it at 3 points**."
> 
> **Senior Dev**: "**I'd like to push back on that estimate a bit.** When I look at the requirements, **there's a risk that** we're not **accounting for** all the **edge cases**."
> 
> **Junior Dev**: "Like what?"
> 
> **Senior Dev**: "**For example**, what happens if the user's session expires mid-request? And we need to handle rate limiting from the external service. Did we **factor that in**?"
> 
> **Junior Dev**: "Oh, I hadn't thought about the rate limiting. **You're right**."
> 
> **Senior Dev**: "**What about** error handling and retries? That adds **complexity**."
> 
> **Junior Dev**: "Yeah, **maybe 5 points makes more sense** when we include all of that."
> 
> **Senior Dev**: "**That sounds more realistic.** And if you need help with the retry logic, just ping me."

**What works here**:
- ✅ Senior challenges respectfully ("I'd like to push back...")
- ✅ Uses questions to guide junior to see the complexity
- ✅ Provides specific examples (session expiry, rate limiting)
- ✅ Junior acknowledges and adjusts estimate
- ✅ Senior offers support at the end

---

## Section 5 — Common Mistakes (5 min)

| ❌ Wrong | ✅ Correct | Explanation | Memory Tip |
|---------|-----------|-------------|------------|
| "This task is 5 points." (sem justificativa) | "I'd estimate this at 5 points **because** we need to update three services." | Estimativas precisam de raciocínio claro. | Always pair estimate + reasoning |
| "This have a risk..." | "This **has** a risk..." / "**There's** a risk that..." | "This" é singular, usa "has". Ou use "There's a risk". | Subject-verb agreement |
| "We need consider the edge cases." | "We need **to** consider the edge cases." | "Need" é sempre seguido de "to" + infinitivo. | need + TO + verb |
| "Maybe this can be more complex." | "This **might be** more complex **than we think**." | "Can" não expressa bem incerteza/possibilidade futura. | might/could for uncertainty |
| "We should factor the testing time." | "We should factor **in** the testing time." | "Factor in" é phrasal verb indivisível. | factor IN something |
| "I think is 8 points." | "I think **it's** 8 points." | Falta o sujeito "it". | Subject is mandatory |
| "This depends of the API." | "This depends **on** the API." | "Depend" usa preposição "on", não "of". | depend ON |
| "What if we split this for two tasks?" | "What if we split this **into** two tasks?" | "Split into" = dividir em partes. | split INTO parts |

---

## Section 6 — Practice Activities (10 min)

### Activity 1: Fill in the Blanks

Complete as frases com as palavras/expressões corretas:

**Word bank**: `factor in | ballpark | complexity | break down | edge cases | depends on | There's a risk | story points`

1. Can you give me a __________ estimate before we dive into the details?
2. The main __________ here comes from the legacy authentication system.
3. We should __________ this epic into smaller, more manageable tasks.
4. Did we __________ the time needed for documentation?
5. __________ that the third-party API might be deprecated soon.
6. We haven't discussed all the possible __________ yet.
7. My estimate is around 8 __________ for this feature.
8. The timeline __________ when the design team finishes the mockups.

---

### Activity 2: Guided Estimation Exercise

**Scenario**: Você está em uma sprint planning e precisa estimar a seguinte task:

**Task**: "Add email notifications when a deployment fails"

**Requirements**:
- Send email to team lead and developer who triggered deployment
- Include deployment logs in email
- Add retry button in email

**Your job**: Escreva uma estimativa completa incluindo:
1. Sua estimativa em story points
2. Reasoning (pelo menos 2 pontos)
3. Pelo menos 1 risk ou dependency que você identifica
4. Uma pergunta de clarificação para o PO

**Template**:
```
I'd estimate this at [X] story points because:
1. [reasoning point 1]
2. [reasoning point 2]

There's [a risk/dependency] that [potential issue].

Could you clarify [your question]?
```

---

### Answer Key

#### Activity 1: Fill in the Blanks
1. **ballpark** — "Can you give me a ballpark estimate before we dive into the details?"
2. **complexity** — "The main complexity here comes from the legacy authentication system."
3. **break down** — "We should break down this epic into smaller, more manageable tasks."
4. **factor in** — "Did we factor in the time needed for documentation?"
5. **There's a risk** — "There's a risk that the third-party API might be deprecated soon."
6. **edge cases** — "We haven't discussed all the possible edge cases yet."
7. **story points** — "My estimate is around 8 story points for this feature."
8. **depends on** — "The timeline depends on when the design team finishes the mockups."

#### Activity 2: Sample Answer

**Example estimation**:

"I'd estimate this at **5 story points** because:
1. We need to integrate with our email service (SendGrid/Mailgun), which requires configuration and testing.
2. We need to capture and format the deployment logs properly, and that might involve some backend refactoring.

There's **a dependency on** having access to the deployment pipeline to test failure scenarios properly.

**Could you clarify** if the retry button should trigger a full redeployment or just send a notification to the ops team?"

**Alternative sample**:

"I'd say **8 points** because:
1. We'll need to implement an email template system if we don't have one already.
2. The retry button functionality adds complexity—it needs authentication and authorization checks.

There's **a risk that** the email delivery might be delayed or fail, so we should also **factor in** implementing a fallback notification method (like Slack).

**What about** rate limiting on the email service? Do we need to handle cases where multiple deployments fail simultaneously?"

---

## Section 7 — Homework

### Practical Task (To Do at Real Work)
**Preparar a estimativa de 3 tasks em inglês (explicando complexidade e riscos).**

Pegue 3 tasks reais do seu backlog (ou crie cenários realistas se não tiver acesso) e escreva estimativas completas em inglês para cada uma, incluindo:

1. **Estimation statement** (ex: "I'd estimate this at X points")
2. **Reasoning** (pelo menos 2 motivos)
3. **Risks or dependencies** identificados
4. **One clarifying question** you would ask

**Format**:
```markdown
## Task 1: [Task title]
**Estimation**: [X points]
**Reasoning**:
- [reason 1]
- [reason 2]

**Risks/Dependencies**: [identify at least one]

**Question**: [clarifying question]
```

**Goal**: Praticar a estrutura completa de comunicação que você usaria em uma sprint planning real.

---

### Week Preview
**Next lesson (Week 6)**: Sprint Retrospectives — Reflecting on What Went Well & What to Improve

Você aprenderá a:
- Expressar feedback construtivo em retrospectivas
- Usar tempos verbais para falar sobre o passado (what happened) e futuro (what we should change)
- Participar de discussões sobre process improvement
- Fazer sugestões de forma colaborativa e positiva

---

## Section 8 — Quick Reference Card

### 🎯 Top 5 Sprint Planning Phrases
1. **"I'd estimate this at [X] points because [reasoning]"** — dar estimativa com justificativa
2. **"There's a risk/dependency that..."** — apontar riscos
3. **"Could you clarify [aspect]?"** — pedir clarificação
4. **"What if we [alternative]?"** — sugerir alternativas
5. **"We should factor in [consideration]"** — lembrar de incluir algo na estimativa

### 📊 Key Vocabulary (Quick Lookup)
- **story points** = pontos de história
- **estimation** = estimativa
- **complexity** = complexidade
- **scope** = escopo
- **risk** = risco
- **dependency** = dependência
- **effort** = esforço
- **break down** = dividir (tarefa)
- **factor in** = considerar/incluir

### ⚠️ Top 3 Errors to Avoid
1. ❌ "This task is 5 points." → ✅ "I'd estimate this at 5 points **because**..."
2. ❌ "We need consider..." → ✅ "We need **to** consider..."
3. ❌ "This depends of..." → ✅ "This depends **on**..."

### 🔑 Grammar Pattern Cheat Sheet
- **Estimation**: I'd estimate/say + [number] + because + [reason]
- **Risk**: There's a risk that + [concern]
- **Clarification**: Could you clarify + [aspect]?
- **Suggestion**: What if we + [alternative]?

---

**End of Lesson Plan**  
_Generated for English for Developers — Intermediate Level — Month 2_
