# Slack Etiquette - Writing Messages & Asking for Help — Lesson Plan

**Method**: Lesson Tradicional (LT)
**Week**: 2 | **Month**: 1 | **Lesson**: 3/24
**Level**: Intermediate | **Duration**: 45–60 min
**Month objective**: Participar de standups, escrever no Slack e fazer code reviews em inglês com confiança
**Prerequisites**: Standup Meetings vocabulary (Week 1)

---

## Section 1 — Warm-up (5 min)

### Discussion Questions

Responda em voz alta (ou por escrito) antes de começar a aula:

1. **Think about your last Slack message in English.** Did you write it yourself or use Google Translate? How did you feel about hitting "Send"?
2. **Have you ever received a Slack message from a colleague and thought "I have no idea what they need from me"?** What was missing in that message?

---

### Quick Assessment

> Sem consultar nada — responda instintivamente. O objetivo é medir o ponto de partida, não testar.

Diga em inglês (ou tente escrever):

1. Como você diz "Estou com uma dúvida sobre o endpoint" no Slack?
2. O que significa a sigla **LGTM** em um PR ou no Slack?
3. Como você pede ajuda de forma profissional sem parecer rude?
4. O que é um "thread" no Slack e quando você deve usá-lo?
5. Como você avisa o time que vai se atrasar para uma reunião?

*(Guarde suas respostas — compare com o que você saber ao final da aula.)*

---

## Section 2 — Core Vocabulary (15 min)

### Vocabulary Table

> Estude a pronúncia (IPA) e o exemplo de uso real. Todos os exemplos são de contexto dev.

| Term | IPA | PT-BR | Real dev context example |
|---|---|---|---|
| **heads up** | /ˈhɛdz ʌp/ | aviso antecipado / alerta | *"Just a heads up — the deploy will cause ~5 min of downtime tonight."* |
| **FYI** | /ˌɛf waɪ ˈaɪ/ | para seu conhecimento (For Your Information) | *"FYI, the API docs were updated. Check the new auth endpoint."* |
| **LGTM** | /ˌɛl dʒiː tiː ˈɛm/ | aprovado / parece bom pra mim (Looks Good To Me) | *"Reviewed your PR — LGTM. Merging now."* |
| **ping** | /pɪŋ/ | mandar mensagem / chamar atenção | *"Can you ping me when the migration is done?"* |
| **thread** | /θrɛd/ | thread / fio de conversa | *"Let's keep this discussion in the thread so the channel stays clean."* |
| **async** | /ˈeɪsɪŋk/ | assíncrono / sem necessidade de resposta imediata | *"I left my update in the channel — async is fine, no need to call."* |
| **blocker** | /ˈblɒkər/ | impedimento / algo que trava o trabalho | *"I have a blocker: I can't access the staging database."* |
| **ETA** | /ˌiː tiː ˈeɪ/ | previsão de chegada / tempo estimado (Estimated Time of Arrival) | *"What's the ETA on that hotfix? The client is waiting."* |
| **standup** | /ˈstændʌp/ | reunião diária rápida (daily) | *"I'll drop my standup update here since I'll be offline at 9am."* |
| **on my radar** | /ɒn maɪ ˈreɪdər/ | no meu radar / estou de olho | *"That bug is on my radar — I'll start looking at it after lunch."* |
| **loop in** | /luːp ɪn/ | incluir alguém na conversa | *"Can you loop in @maria? She owns that service."* |
| **OOO** | /ˌəʊ əʊ ˈəʊ/ | fora do escritório (Out of Office) | *"I'm OOO tomorrow. @carlos is covering for me."* |

---

### Collocations & Key Phrases

> Estas frases aparecem frequentemente no Slack de times de dev. Aprenda como blocos prontos.

| Phrase | Significado em PT-BR | Usage Example |
|---|---|---|
| **Just a heads up** | Só queria avisar / aviso rápido | *"Just a heads up — I'm pushing a fix to staging right now."* |
| **Let me know if you need anything** | Me avisa se precisar de algo | *"I merged the PR. Let me know if you need anything else."* |
| **Can you take a look at...?** | Você pode dar uma olhada em...? | *"Can you take a look at this error? I've been stuck for 20 min."* |
| **I'll keep you posted** | Vou te mantendo informado | *"Still investigating the issue. I'll keep you posted."* |
| **Any updates on...?** | Alguma atualização sobre...? | *"Any updates on the deployment? We're waiting to release."* |
| **Does anyone know how to...?** | Alguém sabe como...? | *"Does anyone know how to configure the Redis TTL in this setup?"* |

---

## Section 3 — Grammar & Communication Patterns (15 min)

### Code Analogy: Slack Message = Well-Structured Function

> Pense em uma boa mensagem no Slack como uma função bem escrita:

```
function askForHelp(context, specificQuestion, whatYouTried) {
  // context      → parâmetros: dá o background necessário
  // question     → return type: deixa claro o que você precisa
  // whatYouTried → error handling: mostra que você já tentou algo
}
```

Uma mensagem sem contexto é como chamar uma função sem passar parâmetros — o resultado é imprevisível e a outra pessoa precisa adivinhar o que você precisa.

---

### Pattern 1 — Asking for Help

**Fórmula:**
```
[Context: what you're working on] + [Specific question: exactly what you need] + [What you tried: shows effort]
```

**Template:**
> *"I'm working on [task/feature]. I'm running into [problem]. I've already tried [X] and [Y], but [result]. Does anyone know how to [specific question]?"*

**Filled Examples:**

**Example A — Production bug:**
> *"I'm working on the payment service. I'm getting a 500 error when the webhook fires, but only in production, not locally. I've already checked the logs and compared env variables — everything looks the same. Does anyone know what else could cause this difference?"*

**Example B — Configuration issue:**
> *"I'm trying to configure JWT expiration in Spring Security. I've checked the docs and set `jwt.expiration=86400`, but the token still expires in 1 hour. Has anyone run into this before?"*

**Example C — Quick async ask:**
> *"Quick question — does the `/users` endpoint require an API key in staging? I'm getting a 401 but I'm not sure if it's my token or the environment config."*

---

### Pattern 2 — Async Status Update

**Fórmula:**
```
[What you worked on] + [Current status / progress] + [Next step or blocker] + [ETA if relevant]
```

**Template:**
> *"Update on [task]: I've [what you did]. Currently [status]. Next step is [X]. ETA: [time]. [Flag any blockers]."*

**Filled Examples:**

**Example A — Missing standup:**
> *"Dropping my update here since I'll miss standup today. Yesterday I finished the migration script and ran it on staging — no issues. Today I'm starting the same on production (lower traffic window). ETA: done by 3pm. No blockers."*

**Example B — In-progress task:**
> *"Update on the auth refactor: the login flow is done and tested. I'm still working on the token refresh logic — it's trickier than expected due to the Redis config. Might need help from @devops later. ETA: EOD today."*

**Example C — Blocked update:**
> *"Update on the S3 upload feature: I'm blocked — I don't have the right IAM permissions on staging. I've already opened a ticket with DevOps (#12345). ETA depends on when they can unblock me."*

---

### Pattern 3 — Offering Help / Volunteering

**Fórmula:**
```
[Acknowledge the problem] + [Your relevant experience or availability] + [Concrete offer]
```

**Template:**
> *"I've dealt with [similar problem] before. [What you know / can do]. Happy to [specific offer] if that helps."*

**Filled Examples:**

**Example A — Offering specific knowledge:**
> *"I've run into that Redis issue before. The default TTL config in Docker is different from the docs. Happy to jump on a call and walk you through the fix."*

**Example B — Offering a review:**
> *"I can take a look at your query — I've been doing a lot of PostgreSQL optimization lately. Just share the query and the EXPLAIN output and I'll give you some feedback."*

**Example C — General availability:**
> *"I'm free after 2pm if you need a second pair of eyes on that bug. Just ping me."*

---

## Section 4 — Real-World Examples (10 min)

### Scenario 1 — Asking for Help with a Production Bug (#backend channel)

**Context:** É segunda-feira de manhã. Um endpoint de pagamento está retornando 500 em produção. Você está no canal `#backend` do Slack.

---

**Message (as sent on Slack):**

> **@dev-team** — Hey everyone, hope you had a good weekend.
>
> I'm looking into a production issue with the `/payments/webhook` endpoint. It's returning a **500 error** intermittently — roughly 1 in every 50 requests. Locally and on staging, I can't reproduce it.
>
> **What I've tried so far:**
> - Checked the application logs → no stack trace, just `Internal Server Error`
> - Compared env variables between staging and production → identical
> - Replicated the exact payload from a failed request → works fine locally
>
> **My guess:** It might be a race condition or a timeout when the payment provider hits the endpoint under load — but I'm not sure.
>
> Does anyone have experience with intermittent 500s in webhook handlers? Or know if there's a way to get more detailed logs from this service in production?
>
> Thanks

---

**Annotations:**

- *"Hope you had a good weekend"* → ✅ Quebra gelo natural, não é obrigatório mas humaniza a mensagem
- *"I'm looking into"* → ✅ Mais natural que "I'm investigating" no contexto de Slack
- *"Intermittently — roughly 1 in every 50 requests"* → ✅ Específico. Ajuda quem vai responder a entender a escala do problema
- *"What I've tried so far:"* → ✅ Mostra esforço, evita respostas do tipo "você já tentou X?" para algo que você já fez
- *"My guess:"* → ✅ Sinaliza que você está raciocínando, não só jogando o problema no colo do time
- *"Does anyone have experience with...?"* → ✅ Pergunta aberta e específica, mais eficaz que "alguém pode me ajudar?"

---

### Scenario 2 — Async Status Update (Can't Make the Standup)

**Context:** São 8h45. Você tem uma consulta médica às 9h e não vai conseguir participar do standup diário no Slack/Huddle. Você posta no canal `#team-updates`.

---

**Message (as sent on Slack):**

> **Dropping my standup update here — I have a doctor's appointment at 9am and won't make the call.**
>
> **Yesterday:**
> - Finished the user authentication refactor (PR #342 is up for review)
> - Fixed the flaky test in `UserServiceTest` — was a timing issue with async mocks
>
> **Today:**
> - Picking up the email notification service (JIRA-890)
> - Will need to sync with @carlos about the email template format at some point today
>
> **Blockers:** None right now.
>
> Back online by 10:30am. Feel free to ping me if anything is urgent.

---

**Annotations:**

- *"Dropping my standup update here"* → ✅ Frase padrão que o time reconhece imediatamente como uma daily assíncrona
- *"I have a doctor's appointment"* → ✅ Suficiente como justificativa — sem detalhes desnecessários
- Estrutura **Yesterday / Today / Blockers** → ✅ Espelha o formato da daily oral — o time sabe onde encontrar cada informação
- *"Will need to sync with @carlos"* → ✅ Menciona a pessoa pelo @nome para que ela veja a mensagem
- *"Feel free to ping me if anything is urgent"* → ✅ Encerra sinalizando disponibilidade sem comprometer sua agenda

---

## Section 5 — Common Mistakes (5 min)

> Estes são os erros mais comuns de devs brasileiros no Slack. Reconheça o padrão para não repeti-lo.

| ❌ Wrong | ✅ Correct | Explicação | Memory tip |
|---|---|---|---|
| *"I am with a doubt about the endpoint."* | *"I have a question about the endpoint."* | Em inglês, não se "está com dúvida" — você "tem uma pergunta". "Doubt" em inglês significa desconfiança/suspeita, não dúvida. | **Doubt ≠ dúvida.** "Doubt" = suspeitar. "Question" = dúvida. |
| *"Any thing you need, call me."* | *"Let me know if you need anything."* | "Any thing" (separado) está errado. Mas o maior problema é a tradução literal de "qualquer coisa". A versão natural é "Let me know if you need anything." | Nunca traduza "qualquer coisa" palavra por palavra. |
| *"Dear team, I would like to inform you that the deploy has been completed successfully."* | *"Just a heads up — deploy is done. ✅"* | Slack é comunicação rápida e direta. Formalidade excessiva soa estranha e leva mais tempo para ler. | Slack = mensagem de texto, não e-mail corporativo. |
| *"There is a bug."* | *"I found a bug in the payment flow — it's throwing a NullPointerException on line 87 when the cart is empty."* | Mensagem sem contexto obriga o leitor a fazer perguntas. Sempre dê: onde, o quê, e impacto. | Contexto = parâmetros da função. Sem parâmetros, a função quebra. |
| *"I will not be in the meeting because I have things to do."* | *"I won't make it to the meeting today — I have a conflict. I'll catch up on the recording."* | "Things to do" soa descuidado. "I have a conflict" é a expressão padrão profissional para conflito de agenda. | "I have a conflict" = tenho um conflito de agenda. Profissional e direto. |
| *"Can you explain me how this works?"* | *"Can you explain how this works?"* | Em inglês, "explain" não pede o pronome antes do complemento. É "explain to me" ou simplesmente "explain how". | "Explain me" → ❌ sempre. "Explain how / Explain to me" → ✅ |
| *"I am not understanding the error."* | *"I don't understand this error."* ou *"I'm having trouble understanding this error."* | "Understand" raramente usa a forma contínua (-ing) em inglês. É um *stative verb* — descreve estado, não ação. | Stative verbs (understand, know, believe) → não usam -ing no presente. |

---

## Section 6 — Practice Activities (10 min)

### Activity 1 — Translate from PT-BR to Natural English

> Abaixo estão 5 mensagens reais de Slack em português. Reescreva cada uma em inglês natural — não faça tradução literal.

1. *"Oi pessoal, estou com uma dúvida sobre o endpoint de autenticação. Alguém pode me ajudar?"*

2. *"Aviso: vou fazer um deploy no ambiente de staging às 15h. Qualquer coisa me fala."*

3. *"Não vou conseguir participar da reunião de amanhã. Pode me contar o que foi decidido?"*

4. *"Já tentei várias coisas mas não estou conseguindo entender o erro. Alguém já viu isso antes?"*

5. *"Terminei a tarefa. Pode revisar quando tiver um tempo?"*

---

#### Answer Key — Activity 1

**1.**
> ❌ *"I am with a doubt about the authentication endpoint. Someone can help me?"*
> ✅ *"Hey team, I have a question about the auth endpoint. Does anyone have a few minutes to help?"*
> **Explicação:** "Doubt" ≠ dúvida. Use "question". "Someone can" → "Does anyone". Adicionar "a few minutes" soa mais natural e respeitoso do tempo do outro.

**2.**
> ❌ *"Warning: I will do a deploy in the staging environment at 3pm. Any thing tell me."*
> ✅ *"Just a heads up — I'm deploying to staging at 3pm. Let me know if you have any concerns."*
> **Explicação:** "Just a heads up" é a expressão padrão para aviso. "Deploying to" é o verbo correto. "Let me know if you have any concerns" substitui "qualquer coisa me fala".

**3.**
> ❌ *"I will not be able to participate in tomorrow's meeting. Can you tell me what was decided?"*
> ✅ *"I won't make it to tomorrow's meeting. Can someone give me a quick recap of what was decided?"*
> **Explicação:** "I won't make it" é mais natural que "I will not be able to participate". "Give me a quick recap" é a expressão idiomática correta.

**4.**
> ❌ *"I already tried many things but I am not understanding the error. Someone saw this before?"*
> ✅ *"I've tried a few things but I still can't figure out this error. Has anyone seen this before?"*
> **Explicação:** "I've tried" (present perfect) mostra tentativas recentes. "I can't figure out" = não consigo entender/resolver. "Has anyone seen" = a pergunta correta para experiência passada.

**5.**
> ❌ *"I finished the task. Can you review when you have a time?"*
> ✅ *"Done with the task — PR is up for review whenever you get a chance."*
> **Explicação:** "Whenever you get a chance" = quando tiver um tempinho (não urgente). "PR is up for review" é a frase padrão ao abrir um pull request para revisão.

---

### Activity 2 — Rewrite Weak Slack Messages

> Estas mensagens existem, mas são fracas: sem contexto, sem especificidade, ou com tom errado. Reescreva usando os padrões da Seção 3.

**Message 1 (weak):**
> *"There's a bug. Can someone help?"*

**Message 2 (weak):**
> *"I'm done for today."*

**Message 3 (weak):**
> *"I don't know how to do the Redis thing."*

---

#### Answer Key — Activity 2

**Message 1 — Rewrite using Pattern 1 (Asking for Help):**
> *"Hey, I found a bug in the checkout flow — the order total isn't being calculated correctly when a discount code is applied. I've checked the `applyDiscount()` function and the values coming in look correct, so the issue might be in how the final price is being saved to the DB. Has anyone worked on this part of the codebase recently?"*
> **Explicação:** Adicionamos: onde está o bug, o que acontece de errado, o que já foi investigado, e uma pergunta específica.

**Message 2 — Rewrite using Pattern 2 (Async Status Update):**
> *"Wrapping up for today. I finished the API rate-limiting feature and opened PR #289 for review. Tomorrow I'm picking up the caching layer for the product search endpoint. No blockers. See you tomorrow!"*
> **Explicação:** Mesmo um update de final de dia deve ter: o que foi feito, o que vem a seguir, e se há algum bloqueio.

**Message 3 — Rewrite using Pattern 1 (Asking for Help):**
> *"Quick question about Redis setup: I'm trying to configure key expiration for the session cache, but the keys aren't expiring even after setting `EXPIRE`. I've read the Redis docs and tried both `EXPIRE` and `EXPIREAT` commands — both return `1` (success) but the key persists. Does anyone know if there's a Docker or Spring config that might be overriding this?"*
> **Explicação:** "The Redis thing" não diz nada. A versão reescrita especifica: o que está tentando fazer, qual comando usou, qual é o resultado inesperado, e onde o problema pode estar.

---

## Section 7 — Homework

### Tarefa Prática (para a semana)

**Tarefa principal:** Reescreva 5 mensagens reais do Slack (ou mensagens que você normalmente escreveria em português) em inglês, usando os padrões desta aula.

- Pelo menos **2 mensagens** devem usar o **Pattern 1** (pedido de ajuda com contexto)
- Pelo menos **1 mensagem** deve usar o **Pattern 2** (status update assíncrono)
- Pelo menos **1 mensagem** deve usar o **Pattern 3** (oferecer ajuda)
- Salve as mensagens originais em português e as versões em inglês para revisão na próxima aula

**Tarefa bônus:** Esta semana, quando alguém no seu time pedir ajuda no Slack, responda em inglês oferecendo ajuda (Pattern 3) — mesmo que seja uma resposta curta como *"I can take a look at that after my current task — ping me in an hour."*

---

### Week Homework (Official)
> Reescrever 5 mensagens reais do Slack em inglês. Praticar pedir ajuda e oferecer ajuda.

---

### Preview — Next Lesson (Aula 4)

**Lesson 4**: Analyzing Real Slack Conversations — Tone & Register *(AR method)*

Você vai analisar conversas reais de Slack de times de desenvolvimento para entender:
- Como o tom muda dependendo do canal (#general vs #incidents vs #code-review)
- Como devs nativos usam abreviações, emojis e formatação
- Como ser direto sem soar rude
- Como responder a feedback sem parecer defensivo

---

## Section 8 — Quick Reference Card

> Guarde este cartão. Use amanhã no trabalho.

---

### Top 8 Slack Phrases

| Phrase | Quando usar |
|---|---|
| *"Just a heads up —"* | Para avisos rápidos antes de uma ação |
| *"Can you take a look at...?"* | Pedir revisão ou opinião |
| *"I'll keep you posted."* | Prometendo dar atualizações |
| *"Any updates on...?"* | Perguntando sobre progresso de outra pessoa |
| *"Let me know if you need anything."* | Ao concluir uma tarefa ou oferecer suporte |
| *"I'm blocked by [X]."* | Reportar impedimento |
| *"Happy to jump on a call."* | Oferecer ajuda por voz/vídeo |
| *"Dropping my standup update here —"* | Iniciar update assíncrono da daily |

---

### The 3 Core Patterns

**Pattern 1 — Asking for Help:**
```
Context → Specific question → What you've tried
"I'm working on [X]. I'm running into [problem]. I've already tried [Y]. Does anyone know [Z]?"
```

**Pattern 2 — Async Status Update:**
```
What I did → Current status → Next step → ETA → Blockers
"Update on [task]: I've [done X]. Currently [status]. Next: [Y]. ETA: [time]. [Blocker if any]."
```

**Pattern 3 — Offering Help:**
```
Acknowledge → Your experience → Concrete offer
"I've dealt with [X] before. Happy to [specific offer] if that helps."
```

---

### Top 3 Errors to Avoid

| ❌ Never say | ✅ Always say |
|---|---|
| *"I am with a doubt"* | *"I have a question"* |
| *"Any thing you need"* | *"Let me know if you need anything"* |
| *"There's a bug."* (sem contexto) | *"I found a bug in [X] — it's doing [Y] when [Z]."* |

---

*Lesson Plan generated for: English for Developers — Month 1, Week 2, Lesson 3/24*
*Next lesson: AR — Analyzing Real Slack Conversations (Tone & Register)*
