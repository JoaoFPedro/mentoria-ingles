# Code Review — Giving and Receiving Feedback — Lesson Plan

**Method**: Lesson Tradicional (LT)  
**Week**: 3 | **Month**: 1 | **Lesson**: 5/24  
**Level**: Intermediate | **Duration**: 45–60 min  
**Month objective**: O aluno consegue participar de standups, escrever no Slack e fazer code reviews em inglês com confiança.  
**Prerequisites**: Lesson 4 (Slack Communication) — conhecimento básico de vocabulário técnico e estruturas de sugestão.

---

## Section 1 — Warm-up (5 min)

### Discussion Questions
Responda brevemente em duplas ou para a turma:

1. **Have you ever received feedback on your code in English? How did it feel?**  
   *Você já recebeu feedback sobre seu código em inglês? Como foi a experiência?*

2. **What makes a good code review comment: specific examples or general advice?**  
   *O que torna um bom comentário de code review: exemplos específicos ou conselhos gerais?*

### Quick Assessment
Antes de começar, avalie seu conhecimento atual:

1. Você sabe diferenciar "suggestion" de "request for changes"?
2. Você conhece 3 formas educadas de pedir mudanças em código?
3. Você sabe como aprovar um PR com elogio específico?
4. Você reconhece verbos modais apropriados para feedback (could, should, must)?
5. Você sabe como fazer uma pergunta de esclarecimento sem soar crítico?

---

## Section 2 — Core Vocabulary (15 min)

### Essential Terms

| Term | IPA | PT-BR | Real Dev Context Example |
|------|-----|-------|--------------------------|
| **approve** | /əˈpruːv/ | aprovar | "I'll **approve** this PR once the tests pass." |
| **nit** | /nɪt/ | detalhe pequeno/cosmético | "**Nit**: missing a space after the comma." |
| **LGTM** | /ɛl dʒiː tiː ɛm/ | "Looks Good To Me" | "**LGTM**! Great refactoring work." |
| **blocker** | /ˈblɑːkər/ | impedimento crítico | "This security issue is a **blocker** for deployment." |
| **nitpick** | /ˈnɪtpɪk/ | apontar detalhes menores | "Just **nitpicking** here: rename `temp` to `userId`." |
| **refactor** | /ˌriːˈfæktər/ | refatorar | "Consider **refactoring** this into smaller functions." |
| **edge case** | /ɛdʒ keɪs/ | caso extremo | "Have you tested this **edge case** with null values?" |
| **merge conflict** | /mɜːrdʒ ˈkɑːnflɪkt/ | conflito de merge | "You have a **merge conflict** in the config file." |
| **code smell** | /koʊd smɛl/ | "cheiro" de código ruim | "Multiple nested loops are a **code smell** here." |
| **PR** (Pull Request) | /piː ɑːr/ | solicitação de merge | "I left comments on your **PR** about error handling." |

### Collocations & Key Phrases

| Phrase | Meaning | Usage Example |
|--------|---------|---------------|
| **Request changes** | Pedir alterações obrigatórias | "I'm **requesting changes** due to the security vulnerability." |
| **Looks good to me** | Parece bom para mim (aprovação) | "**Looks good to me**—nice work on the async handling!" |
| **Minor suggestion** | Sugestão menor/opcional | "**Minor suggestion**: add a comment explaining this regex." |
| **Consider using...** | Considere usar... (sugestão educada) | "**Consider using** a Map instead of nested objects here." |
| **Have you thought about...?** | Você já pensou em...? (questão reflexiva) | "**Have you thought about** caching these API results?" |
| **Could you clarify...?** | Você poderia esclarecer...? | "**Could you clarify** the purpose of this helper function?" |

---

## Section 3 — Grammar & Communication Patterns (15 min)

### Main Pattern: Modal Verbs for Feedback Politeness

**Formula:**  
`[Modal Verb] + [Base Verb] + [Suggestion/Question]`

**Politeness Scale (do mais suave ao mais direto):**
- **Could** — mais educado, sugestão opcional  
- **Should** — recomendação forte  
- **Must** — obrigatório, crítico  

**Examples:**
- ✅ "You **could** add a type annotation here." *(sugestão suave)*
- ✅ "You **should** validate user input before processing." *(recomendação)*
- ✅ "We **must** fix this memory leak before merging." *(obrigatório)*

### Code Analogy
Pense nos modais como níveis de severidade de linting:
- `could` → warning (aviso opcional)
- `should` → error (erro que deve ser corrigido)
- `must` → critical (bloqueio de build)

### Sub-Pattern 1: Giving Constructive Suggestions

**Formula:**  
`[Observation] + Consider/What about/How about + [Suggestion]`

**Examples:**
1. "This works, but **consider** extracting this logic into a separate function."
2. "**What about** using a constant for this magic number?"
3. "**How about** adding a try-catch block around the API call?"

**Quando usar:** Para sugestões educadas que melhoram o código mas não são críticas.

---

### Sub-Pattern 2: Asking Clarifying Questions

**Formula:**  
`Could you explain/clarify/elaborate on + [What you don't understand]?`

**Examples:**
1. "**Could you explain** why we're using a while loop instead of forEach?"
2. "**Could you clarify** the expected behavior when the API returns null?"
3. "**Could you elaborate on** the trade-offs of this approach?"

**Quando usar:** Quando algo não está claro, mas você quer entender antes de criticar.

---

### Sub-Pattern 3: Approving with Specific Praise

**Formula:**  
`LGTM! + [Specific positive observation]`

**Examples:**
1. "**LGTM!** I really like how you handled the error cases."
2. "**LGTM!** Great work simplifying the state management logic."
3. "**LGTM!** The unit tests are comprehensive and well-organized."

**Quando usar:** Sempre que aprovar—seja específico sobre o que está bom.

---

### Sub-Pattern 4: Requesting Changes with Justification

**Formula:**  
`[Issue] + This/That + [Consequence] + Please + [Action]`

**Examples:**
1. "**This endpoint is missing authentication.** That **could expose user data.** Please **add auth middleware.**"
2. "**This regex doesn't handle Unicode.** That **will break for international users.** Please **update the pattern.**"
3. "**These tests are commented out.** That **makes CI unreliable.** Please **enable or remove them.**"

**Quando usar:** Para mudanças obrigatórias—sempre justifique o porquê.

---

## Section 4 — Real-World Examples (10 min)

### Example 1: PR Approval with Constructive Feedback

**Scenario:** Reviewer aprova um PR mas sugere melhorias opcionais.

```markdown
**Alex (Reviewer):**
LGTM! This refactoring makes the code much more readable.

A few minor suggestions (not blocking):
- Consider adding JSDoc comments to the public methods
- The variable name `temp` could be more descriptive—maybe `processedData`?
- Have you thought about memoizing the result of `calculateTotal()`? 
  It's called multiple times with the same input.

Great work overall! 🎉
```

**O que funciona aqui:**
- ✅ Aprovação clara no início ("LGTM!")
- ✅ Elogio específico ("makes the code much more readable")
- ✅ Indica que sugestões são opcionais ("not blocking")
- ✅ Usa "consider" e "could" para suavidade
- ✅ Faz pergunta reflexiva ("Have you thought about...")

---

### Example 2: Requesting Changes with Respectful Tone

**Scenario:** Reviewer encontra problemas que precisam ser resolvidos antes do merge.

```markdown
**Jordan (Reviewer):**
Thanks for this PR! The feature looks solid, but I'm requesting changes 
for a couple of critical issues:

**Blocker:**
- Line 47: This API call doesn't handle network errors. That could crash 
  the app if the connection fails. Please add a try-catch with user feedback.

**Should fix:**
- Line 89: The `userId` variable is used before checking if it exists. 
  Could you add a null check here?

**Nit:**
- Line 102: Missing semicolon (linting should catch this).

Let me know if you have questions about any of this!
```

**O que funciona aqui:**
- ✅ Agradece pelo trabalho ("Thanks for this PR!")
- ✅ Categoriza feedback por severidade (Blocker, Should fix, Nit)
- ✅ Explica consequências ("could crash the app")
- ✅ Usa "please" e "could you" para educação
- ✅ Se oferece para esclarecer ("Let me know if...")

---

## Section 5 — Common Mistakes (5 min)

Erros típicos de brasileiros ao fazer code reviews em inglês:

| ❌ Wrong | ✅ Correct | Explanation | Memory Tip |
|----------|------------|-------------|------------|
| "You **need to** change this." | "**Please** change this." / "You **should** change this." | "Need to" soa muito direto/autoritário | Use "please" ou modais para suavizar |
| "This is wrong." | "This **might not work** as expected." / "I think **there's an issue** here." | "Wrong" é agressivo sem contexto | Suavize com "might" ou "I think" |
| "Why you did this?" | "**Could you explain why** you chose this approach?" | Ordem errada + falta de educação | Modal + subject + verb |
| "**Approve** with suggestions." | "**LGTM** with minor suggestions." / "Approving, but consider..." | "Approve with suggestions" não é idiomático | Use LGTM ou "Approving, but..." |
| "Change the name of this **variable**." | "**Could you rename** this variable?" / "Consider **renaming** this variable." | Imperativo direto é rude | Use modal ou "consider" |
| "I **don't understand** your code." | "**Could you clarify** the logic here?" / "**Could you help me understand** this part?" | "Don't understand" parece crítica | Foque na clarificação, não na falta de entendimento |
| "This have a bug." | "This **has** a bug." / "I **found** a bug here." | Erro de conjugação (have vs has) | "This/that/it" sempre usa "has" |

---

## Section 6 — Practice Activities (10 min)

### Activity 1: Match the Tone to the Situation

**Instructions:** Para cada situação, escolha o comentário mais apropriado.

**Situation 1:** Você encontrou um erro crítico de segurança.
- A) "This is wrong."
- B) "This authentication bypass is a blocker—please add token validation."
- C) "Consider adding auth here."

**Situation 2:** Você tem uma sugestão de performance não-crítica.
- A) "You must optimize this loop."
- B) "This loop is slow."
- C) "Consider using a Set instead of an array for faster lookups."

**Situation 3:** Você quer entender uma decisão de design.
- A) "Why did you do this?"
- B) "Could you explain the reasoning behind this approach?"
- C) "I don't understand this."

**Situation 4:** Você quer aprovar com um pequeno ajuste.
- A) "LGTM! Just a nit: add a space after the comma."
- B) "Approve but fix the spacing."
- C) "Good but change the format."

---

### Activity 2: Rewrite These Comments Professionally

**Instructions:** Reescreva cada comentário de forma mais educada e profissional.

1. **Original:** "This function is bad."  
   **Your rewrite:** ___________________________

2. **Original:** "Change this variable name."  
   **Your rewrite:** ___________________________

3. **Original:** "Why you used var instead of const?"  
   **Your rewrite:** ___________________________

4. **Original:** "This will not work."  
   **Your rewrite:** ___________________________

5. **Original:** "You forgot to handle errors."  
   **Your rewrite:** ___________________________

---

### Activity 3: Write Complete Code Review Comments

**Instructions:** Para cada código abaixo, escreva um comentário de review (aprovação, sugestão, ou pedido de mudança).

**Code Sample 1:**
```javascript
function getData() {
  return fetch('/api/users').then(res => res.json())
}
```
**Your comment:** ___________________________

**Code Sample 2:**
```javascript
const x = user.name.toUpperCase()
console.log(x)
```
**Your comment:** ___________________________

---

### Answer Key

#### Activity 1: Match the Tone
1. **B** — Situação crítica exige clareza e justificativa (blocker)
2. **C** — Sugestão não-crítica usa "consider" e explica benefício
3. **B** — Pergunta educada com "Could you explain"
4. **A** — Aprovação com pequeno ajuste marcado como "nit"

#### Activity 2: Rewrite Comments
1. ✅ "This function could be improved—consider breaking it into smaller functions." / "This function has high complexity. Could you refactor it?"
2. ✅ "Consider renaming this variable to something more descriptive, like `userId`." / "Could you rename this variable for clarity?"
3. ✅ "Could you explain why you used `var` instead of `const` here?" / "Have you considered using `const` instead of `var`?"
4. ✅ "This might not work as expected with null values. Could you add a check?" / "I think there's an issue here with edge cases—have you tested with empty arrays?"
5. ✅ "Could you add error handling for this API call? Without it, the app might crash if the request fails." / "Please add a try-catch block here to handle potential errors."

**Padrões importantes:**
- Sempre use modais (could, should, might) para suavizar
- Ofereça contexto ou consequência
- Use "consider", "have you thought about", ou "could you" para sugestões
- Para erros, explique o risco e sugira solução

#### Activity 3: Write Complete Comments

**Code Sample 1 — Missing error handling:**
✅ Example answer:
```
This looks good, but it's missing error handling. If the API call fails, 
the error will propagate up uncaught. Could you add a .catch() block or 
wrap this in try-catch? For example:

  return fetch('/api/users')
    .then(res => res.json())
    .catch(err => {
      console.error('Failed to fetch users:', err)
      return []
    })
```

**Code Sample 2 — Poor naming and console.log:**
✅ Example answer:
```
A couple of suggestions:
- Consider renaming `x` to something more descriptive like `uppercasedName`
- Is this console.log for debugging? If so, please remove it before merging, 
  or replace it with proper logging if needed for production.
```

---

## Section 7 — Homework

### Practical Task: Real Code Review Practice

**Durante esta semana, escreva 5 comentários de code review em inglês no seu trabalho real (ou em projetos open source). Tipos necessários:**

1. **Aprovação com elogio específico** — Aprove um PR e destaque algo bem feito
2. **Sugestão de melhoria** — Use "consider" ou "what about" para uma sugestão não-crítica
3. **Pedido de mudança justificado** — Peça uma alteração explicando o porquê
4. **Elogio com pequeno ajuste** — Aprove mas aponte um "nit"
5. **Pergunta de esclarecimento** — Use "Could you explain/clarify..." para algo não claro

**Entregável:** Screenshot ou texto dos 5 comentários (pode anonimizar nomes/código se necessário).

---

### Week 3 Homework (Combined)

**Escrever 5 comentários de code review em inglês (aprovação, sugestão, pedido de mudança, elogio, pergunta).**

---

### Preview of Next Lesson

**Lesson 6/24 — Code Review: Produção Escrita (PE)**  
Na próxima aula, você vai praticar intensivamente escrevendo diferentes tipos de comentários de code review em cenários realistas. Vamos revisar os comentários em grupo e refinar o tom e a clareza de cada feedback.

**Prepare-se:** Traga exemplos de code reviews que você recebeu ou deu (pode ser em português) para discutirmos como melhorar em inglês.

---

## Section 8 — Quick Reference Card

### 📋 Copy this to your notes:

**Top 5 Phrases for Code Review:**
1. **LGTM!** — Looks good to me (aprovação)
2. **Consider [action]** — Sugestão educada
3. **Could you clarify...?** — Pedido de esclarecimento
4. **This [issue] could [consequence]. Please [solution].** — Request changes
5. **Nit:** — Pequeno detalhe não-crítico

**Modal Verbs Politeness:**
- **Could** → sugestão suave (warning)
- **Should** → recomendação forte (error)
- **Must** → obrigatório (critical)

**Top 3 Errors to Avoid:**
1. ❌ "This is wrong" → ✅ "I think there's an issue here"
2. ❌ "You need to change" → ✅ "Please change" / "Could you change"
3. ❌ "Why you did..." → ✅ "Could you explain why..."

**Categories for Organizing Feedback:**
- **Blocker** — Crítico, impede merge
- **Should fix** — Importante mas não crítico
- **Nit** — Detalhe cosmético/menor

---

**End of Lesson Plan**  
*Generated for EnglishMentor/LessonPlans — Lesson Tradicional (LT) methodology*
