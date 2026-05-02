# Standup Meetings: Role-Play & Simulation - Lesson Plan

## Metadata

- **Level**: Intermediate
- **Duration**: 45-60 min
- **Prerequisites**: Ter completado `StandupMeetings-Intermediate-LessonPlan.md` (Aula 1 da Week 1)
- **Methodology**: Role-Play & Simulação (`RP`)
- **Learning Objectives**: Ao final desta aula, o aluno será capaz de:
  1. Conduzir uma standup completa em inglês sem roteiro
  2. Reagir a perguntas inesperadas do tech lead ou PO
  3. Adaptar seu update quando há mudança de contexto (bug, escopo, blocker)
  4. Usar fillers e stalling phrases naturais quando precisa pensar

## Index

- [1. Warm-up: Rapid Fire Standup](#1-warm-up-rapid-fire-standup)
- [2. Toolbox Review](#2-toolbox-review)
- [3. Simulation Round 1: Standard Standup](#3-simulation-round-1-standard-standup)
- [4. Simulation Round 2: Standup Under Pressure](#4-simulation-round-2-standup-under-pressure)
- [5. Simulation Round 3: Async Standup on Slack](#5-simulation-round-3-async-standup-on-slack)
- [6. Feedback & Error Review](#6-feedback--error-review)
- [7. Homework / Follow-up](#7-homework--follow-up)

---

## 1. Warm-up: Rapid Fire Standup

**Duração**: 5 min

**Instructions** (para o mentor):
Sem preparação. O aluno faz um standup update improvisado sobre o que realmente fez ontem (ou inventa). O mentor cronometra - máximo 60 segundos. O objetivo é avaliar fluência natural e identificar pontos a trabalhar na aula.

**Rules**:
- No Portuguese allowed
- Maximum 60 seconds
- Must cover: yesterday, today, blockers

**O mentor anota**:
- [ ] Conseguiu cobrir os 3 pontos?
- [ ] Usou os tempos verbais corretos?
- [ ] Foi conciso ou se perdeu em detalhes?
- [ ] Usou algum filler/stalling phrase?
- [ ] Quais erros cometeu?

---

## 2. Toolbox Review

**Duração**: 5 min

Revisão rápida das ferramentas da Aula 1 que vamos usar nas simulações.

### Fillers & Stalling Phrases (NOVO)

Na vida real, você vai precisar de tempo para pensar. Não fique em silêncio - use estas frases para "comprar tempo" enquanto organiza o pensamento:

| Phrase | Quando usar | Naturalidade |
|---|---|---|
| "So..." | Para começar qualquer fala | Muito natural |
| "Let me think..." | Quando precisa de 2-3 segundos | Natural |
| "Good question..." | Quando te perguntam algo inesperado | Muito natural |
| "Basically, what happened was..." | Para introduzir uma explicação | Natural |
| "How do I put this..." | Quando não sabe como expressar algo | Natural, mostra esforço |
| "I'd have to double-check, but..." | Quando não tem certeza de um dado | Profissional |
| "Off the top of my head..." | Para dar resposta rápida sem certeza total | Informal/natural |

### Recovery Phrases (quando você trava)

| Situation | What to say |
|---|---|
| Esqueceu uma palavra | "What's the word... you know, the thing that..." |
| Perdeu o fio da conversa | "Sorry, where was I? Oh right..." |
| Não entendeu a pergunta | "Sorry, could you say that again?" |
| Quer reformular o que disse | "Actually, let me rephrase that..." |
| Não sabe responder | "I'm not sure about that. Let me check and get back to you." |

---

## 3. Simulation Round 1: Standard Standup

**Duração**: 15 min (3 cenários x 5 min cada)

**Instructions** (para o mentor):
O mentor faz o papel de Scrum Master conduzindo a daily. O aluno é o backend dev. O mentor reage naturalmente e pode fazer **1 pergunta follow-up** por cenário.

---

### Scenario A: "Sprint Normal"

**Context card** (entregue ao aluno):

> **Your sprint context:**
> - You're working on a user notification microservice (Java/Spring Boot)
> - Yesterday: you implemented the email notification endpoint and wrote integration tests
> - Today: you plan to add SMS notification support via Twilio API
> - Blockers: none
>
> **Your tickets:**
> - `NOTIF-42`: Email notification endpoint ✅ Done
> - `NOTIF-43`: SMS notification via Twilio 🔄 In Progress
> - `NOTIF-44`: Push notification (not started)

**Mentor opens with**: "Alright, let's get started. [Student name], you're up."

**After the student's update, mentor asks ONE of**:
- "How's the test coverage looking on the email endpoint?"
- "Do you think you'll finish the Twilio integration today?"
- "Is there anything from the notification service that touches the order flow?"

**Evaluation criteria**:
- [ ] Used past tense for yesterday
- [ ] Used future/present continuous for today
- [ ] Was concise (under 60 seconds)
- [ ] Mentioned ticket numbers or task names
- [ ] Responded to follow-up question naturally

---

### Scenario B: "You Have a Blocker"

**Context card**:

> **Your sprint context:**
> - You're building a REST API for the inventory management system (Node.js/Express)
> - Yesterday: you started the stock update endpoint, but discovered the database schema doesn't match the new requirements
> - Today: you can't proceed until the database migration is approved by the DBA
> - Blocker: waiting on DBA approval for schema migration (`INFRA-201`)
> - In the meantime: you plan to write unit tests for existing endpoints
>
> **Urgency**: The feature is needed for the next release in 5 days

**Mentor opens with**: "Next up - how's the inventory API going?"

**After update, mentor asks ONE of**:
- "Have you reached out to the DBA directly? Should I help escalate?"
- "Can you work on any other part of the feature while waiting?"
- "How critical is this for the sprint goal?"

---

### Scenario C: "Context Switch - Production Incident"

**Context card**:

> **Your sprint context:**
> - You were supposed to work on the caching layer for the search service
> - Instead: yesterday afternoon you got pulled into a P1 production incident - the payment service was returning 500 errors for ~5% of transactions
> - You found the root cause: a race condition in the retry logic
> - You pushed a hotfix at 8pm, it's been stable since
> - Today: you need to write a post-mortem and then try to get back to the caching task
> - The caching task is now behind schedule

**Mentor opens with**: "I heard there was some excitement yesterday. What happened?"

**After update, mentor asks ONE of**:
- "Do we need to update the sprint scope?"
- "Is the hotfix a proper fix or do we need a follow-up ticket?"
- "Who else should be involved in the post-mortem?"

---

## 4. Simulation Round 2: Standup Under Pressure

**Duração**: 10 min

**Instructions**: Esta rodada é mais desafiadora. O mentor introduz situações inesperadas para testar a capacidade de improviso do aluno.

### Scenario D: "The PO Joins and Asks Questions"

**Setup**: O mentor agora faz o papel de **PO** que ouve o update e faz perguntas de negócio (não técnicas).

**Context card**:

> **Your sprint context:**
> - Working on the checkout flow refactoring
> - Yesterday: refactored the cart validation logic and improved error messages
> - Today: working on the discount code validation
> - No blockers technically, but you're concerned about scope creep - the PO keeps adding edge cases

**The PO interrupts during/after your update with**:
- "Wait - are we handling the case where a discount code is expired but the user already added it to cart?"
- "The business team wants to know if we can also add support for percentage-based discounts in this sprint."
- "Can we get a demo of the checkout flow by Thursday?"

**O aluno pratica**:
- Responder perguntas de negócio sem jargão técnico excessivo
- Negociar escopo educadamente: "That's a great point. I think we should add that as a separate ticket so we don't risk the current sprint goal."
- Dar prazos realistas: "I can have a basic demo ready by Thursday, but the discount code feature won't be complete by then."

---

### Scenario E: "You Didn't Do What You Said You Would"

**Setup**: Na standup anterior, você disse que ia terminar a feature X. Não terminou.

**Context card**:

> **Your sprint context:**
> - Yesterday's standup: you said you'd finish the user profile API
> - What actually happened: you underestimated the complexity, spent 4 hours debugging a serialization issue, and only completed 60% of the work
> - Today: you'll continue and realistically finish by tomorrow
> - No blockers, just underestimation

**Key phrases to practice**:
- "So about the profile API - I didn't finish it as expected."
- "I ran into a serialization issue that was more complex than anticipated."
- "I underestimated the effort on this one."
- "Realistically, I'll have it done by tomorrow."

**O mentor observa**: O aluno consegue ser honesto sem se desculpar excessivamente? Em culturas anglo-saxãs, é melhor ser direto sobre atrasos do que dar desculpas elaboradas.

---

## 5. Simulation Round 3: Async Standup on Slack

**Duração**: 10 min

**Instructions**: Muitos times internacionais fazem standups assíncronas no Slack (por diferença de fuso horário). O aluno pratica escrever updates no formato de mensagem Slack.

### Format: Slack Standup Bot

Muitos times usam bots como Geekbot ou Standup.ly. O formato padrão é:

```
🟢 *What did you do since last standup?*
• [item 1]
• [item 2]

🔵 *What are you working on today?*
• [item 1]
• [item 2]

🔴 *Any blockers?*
• [item or "None"]
```

### Practice: Write 3 Async Updates

**Cenário 1** - Dia tranquilo:
> Você fez review de PRs e avançou na feature de relatórios. Hoje vai terminar a feature e abrir PR.

Escreva: _______________

**Cenário 2** - Dia com problema:
> CI pipeline quebrada por 2 horas. Depois que voltou, descobriu que os testes de integração estão falhando por causa de uma dependência atualizada. Hoje vai fixar os testes e investigar a causa root da pipeline quebrada.

Escreva: _______________

**Cenário 3** - Blocker real:
> Você precisa de review no seu PR (#347) que está aberto há 2 dias. Sem isso, não pode mergear e a feature depende disso para a release de sexta.

Escreva: _______________

### Answer Key

**Cenário 1**:
```
🟢 *Yesterday*
• Reviewed 2 PRs from the frontend team
• Made progress on the reporting feature - finished the data aggregation layer

🔵 *Today*
• Wrapping up the reporting feature (adding the export endpoint)
• Opening a PR once tests pass

🔴 *Blockers*
• None
```

**Cenário 2**:
```
🟢 *Yesterday*
• Lost ~2 hours to a broken CI pipeline (turned out to be a Docker image issue)
• After CI was back, found that integration tests are failing due to a dependency update (axios 2.x breaking change)

🔵 *Today*
• Fixing the integration tests (pinning axios version or migrating to new API)
• Investigating root cause of the CI pipeline failure with DevOps

🔴 *Blockers*
• No hard blockers, but the CI instability is slowing things down
```

**Cenário 3**:
```
🟢 *Yesterday*
• Addressed review comments on PR #347 (auth middleware refactoring)
• Added the extra test cases that Ana requested

🔵 *Today*
• Waiting on final review for PR #347 to merge
• If merged, I'll start on the session management ticket

🔴 *Blockers*
• ⚠️ PR #347 has been open for 2 days - need a review to unblock the release. Could someone take a look? cc @backend-team
```

**Dicas de formatação Slack**:
- Use bullet points (•) para facilitar leitura
- Use emojis com moderação - eles ajudam a scanear rápido
- Seja mais detalhado que na standup oral (people will read it async, without context)
- Tag pessoas/canais quando precisa de ação: `cc @name` ou `cc @team-channel`
- Use `⚠️` para urgência

---

## 6. Feedback & Error Review

**Duração**: 5 min

**Instructions** (para o mentor):
Revise as anotações feitas durante as simulações. Organize o feedback em 3 categorias:

### What You Did Well ✅
- [Pontos positivos observados durante as simulações]

### Errors to Fix 🔧

| What you said | Better version | Type of error |
|---|---|---|
| [erro observado] | [correção] | Grammar / Vocabulary / Structure |
| [erro observado] | [correção] | Grammar / Vocabulary / Structure |

### Patterns to Practice 🎯
- [Pattern que o aluno precisa reforçar - ex: "You tend to use present tense for past actions"]
- [Sugestão de como melhorar - ex: "Before each standup, mentally tag your updates: past/present/future"]

---

## 7. Homework / Follow-up

- [ ] **Daily practice**: Faça uma "standup mental" em inglês toda manhã durante a semana (30 seg, mentalize ou fale em voz alta)
- [ ] **Slack practice**: Escreva 2 standup updates assíncronos no formato Slack (pode ser fictício ou real) e traga para a próxima aula
- [ ] **Listening**: Encontre um vídeo de standup/daily scrum em inglês no YouTube, assista 3 vezes: 1) sem legenda, 2) com legenda em inglês, 3) sem legenda de novo
- [ ] **Self-recording**: Grave um áudio de 60 segundos com seu standup update. Ouça e identifique 2 coisas para melhorar.
- [ ] **Vocabulary flashcards**: Crie flashcards (Anki ou papel) com os phrasal verbs: look into, pick up, wrap up, spin up, roll back, run into, pair with, circle back on

**Next lesson**: Week 2, Aula 3 -- **Slack Etiquette: Writing Messages & Asking for Help**
