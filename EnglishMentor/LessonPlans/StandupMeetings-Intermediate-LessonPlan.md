# Standup Meetings: Reporting Your Progress - Lesson Plan

## Metadata

- **Level**: Intermediate
- **Duration**: 45-60 min
- **Prerequisites**: Vocabulário básico de programação em inglês; familiaridade com o formato de daily standup
- **Learning Objectives**: Ao final desta aula, o aluno será capaz de:
  1. Reportar progresso em uma daily standup de forma clara e concisa
  2. Comunicar blockers usando vocabulário preciso
  3. Descrever próximos passos sem traduzir mentalmente do português
  4. Usar phrasal verbs e collocations naturais do contexto de standups

## Index

- [1. Warm-up](#1-warm-up)
- [2. Vocabulary Focus](#2-vocabulary-focus)
- [3. Core Content](#3-core-content)
- [4. Real-World Examples](#4-real-world-examples)
- [5. Practice Activities](#5-practice-activities)
- [6. Common Mistakes](#6-common-mistakes)
- [7. Homework / Follow-up](#7-homework--follow-up)

---

## 1. Warm-up

**Discussion Questions** (5 min):
- Como é a daily standup no seu time hoje? É em inglês, português ou misto?
- Qual parte da standup te dá mais trabalho em inglês: falar o que fez, o que vai fazer, ou explicar um blocker?

**Quick Assessment**:
Tente descrever em inglês, em 2-3 frases, o que você fez ontem no trabalho. Não se preocupe com perfeição - quero ver seu ponto de partida.

> Exemplo do que esperamos ao final da aula:
> "Yesterday I finished the API integration with the payment gateway. I had to refactor the error handling because the external service was returning inconsistent status codes. Today I'll work on writing the unit tests for that module."

---

## 2. Vocabulary Focus

### Termos Essenciais

| English Term | Pronunciation (IPA) | Portuguese | Example in Context |
|---|---|---|---|
| blocker | /ˈblɒk.ər/ | impedimento | "I have a blocker - I need access to the staging database." |
| deployment | /dɪˈplɔɪ.mənt/ | deploy/implantação | "The deployment to production is scheduled for Friday." |
| pull request (PR) | /pʊl rɪˈkwɛst/ | pull request | "I'm waiting on a PR review from the backend team." |
| to ship (a feature) | /ʃɪp/ | entregar/lançar | "We need to ship this feature by end of sprint." |
| to spin up | /spɪn ʌp/ | subir/iniciar | "I'll spin up a new instance to test the fix." |
| to roll back | /roʊl bæk/ | reverter | "We had to roll back the last deployment." |
| to look into | /lʊk ˈɪn.tuː/ | investigar | "I'll look into that bug after the standup." |
| to pick up | /pɪk ʌp/ | pegar (uma tarefa) | "I'll pick up the authentication ticket today." |
| to wrap up | /ræp ʌp/ | finalizar | "I'm wrapping up the migration script." |
| to be blocked on | /blɒkt ɒn/ | estar bloqueado por | "I'm blocked on the API credentials from DevOps." |
| scope creep | /skoʊp kriːp/ | aumento de escopo | "This ticket has some scope creep - should we split it?" |
| bandwidth | /ˈbænd.wɪdθ/ | capacidade/disponibilidade | "I don't have bandwidth to take on another task." |
| trade-off | /ˈtreɪd.ɒf/ | troca/compromisso | "There's a trade-off between performance and readability here." |

### Collocations & Phrases

- **"to make progress on"**: avançar em algo -- "I made good progress on the refactoring yesterday."
- **"to run into (an issue)"**: encontrar/esbarrar em um problema -- "I ran into a dependency conflict."
- **"to pair with (someone)"**: parear com alguém -- "I need to pair with Maria on the database migration."
- **"to push (code/changes)"**: enviar código -- "I pushed the fix to the feature branch."
- **"to get unblocked"**: se desbloquear -- "I need to talk to DevOps to get unblocked."
- **"to circle back on"**: voltar a um assunto -- "Let's circle back on that after the sprint review."
- **"heads up"**: aviso rápido -- "Heads up - the CI pipeline is broken right now."
- **"end of day (EOD)"**: final do dia -- "I'll have the PR ready by EOD."

---

## 3. Core Content

### 3.1. A Estrutura da Standup: As 3 Perguntas

**Explanation** (em PT-BR):
A daily standup gira em torno de 3 perguntas. A ideia é ser **conciso** (30-90 segundos por pessoa). Não é uma reunião de status detalhado - é um checkpoint rápido de sincronização.

**In English - The 3 Questions**:
1. **What did I work on yesterday?** (ou "since last standup")
2. **What am I working on today?**
3. **Do I have any blockers?**

**Code Analogy**:
> Pense na standup como um `git status` do seu trabalho. Você não precisa dar o `git log --all` completo - só o resumo das mudanças mais relevantes. Seja como um `git log --oneline`: curto, informativo, direto ao ponto.

**Patterns**:

> **Yesterday / Since last standup:**
> "Yesterday I [past tense verb] + [what you did]."
> Example: "Yesterday I **refactored** the authentication middleware."

> **Today / Plan:**
> "Today I'm going to [base verb] + [what you plan to do]."
> "Today I'll [base verb] + [what you plan to do]."
> Example: "Today I'm going to **write** unit tests for the payment service."

> **Blockers:**
> "I'm blocked on [what's blocking you]."
> "I need [what you need] to move forward."
> "No blockers on my end."
> Example: "I'm blocked on the **API credentials** - I need DevOps to set up the service account."

---

### 3.2. Verb Tenses: Qual Tempo Usar em Cada Parte

**Explanation** (em PT-BR):
Um erro muito comum de devs brasileiros é misturar os tempos verbais na standup. Cada parte da standup usa um tempo diferente, e manter a consistência faz sua fala soar muito mais natural.

**In English - The Tense Map**:

| Standup Section | Tense | Why |
|---|---|---|
| What I did | **Simple Past** | Completed actions: "I fixed", "I deployed" |
| What I'm doing | **Present Continuous** or **going to** | Current/planned actions: "I'm working on", "I'm going to write" |
| Blockers | **Present Simple** or **Present Continuous** | Current state: "I need", "I'm waiting for" |

**Code Analogy**:
> É como o ciclo de vida de uma Promise:
> - **Yesterday** = `resolved` ou `rejected` (já terminou)
> - **Today** = `pending` (está acontecendo ou vai acontecer)
> - **Blockers** = `rejected` com `reason` (o que deu errado e por quê)

**Patterns com exemplos**:

> **Simple Past (Yesterday):**
> - "I **finished** the database migration."
> - "I **reviewed** two PRs from the frontend team."
> - "I **investigated** the memory leak in the order service."

> **Present Continuous / Going to (Today):**
> - "I'm **working on** the caching layer for the search endpoint."
> - "I'm **going to start** the integration tests."
> - "I'll **continue** with the API refactoring."

> **Present Simple (Blockers):**
> - "I **need** access to the production logs."
> - "I'm **waiting for** the design specs from the product team."
> - "The staging environment **is down**, so I can't test."

---

### 3.3. Sendo Conciso: Menos é Mais

**Explanation** (em PT-BR):
Brasileiros tendem a dar muitos detalhes na standup porque queremos contextualizar tudo. Em standups internacionais, a expectativa é ser **direto e breve**. Se alguém quiser detalhes, vai perguntar. A regra é: se leva mais de 1 minuto, você está falando demais.

**In English**:
Keep it short. Your standup update should be 30-60 seconds. If you need a longer discussion, say: "Can we take this offline?" or "Let's sync after the standup."

**Pattern - The "Verb + Object" Formula**:
> Em vez de explicar todo o contexto, use a fórmula: **[Verb] + [Object/Task]**
>
> Too long: "So yesterday what I did was, I was looking at the code and I found that the method that handles the payment processing had a problem with null values, so I had to change the validation logic..."
>
> Just right: "Yesterday I **fixed a null pointer issue** in the payment service."

**Key Phrases for Staying Concise**:
- "In short, ..." -- para resumir
- "The main thing is ..." -- para destacar o mais importante
- "Let's take this offline." -- para tirar discussões longas da standup
- "I can elaborate after the standup." -- para oferecer mais detalhes depois
- "Long story short, ..." -- para resumir uma história complexa

---

## 4. Real-World Examples

### Scenario 1: Standup Normal - Tudo Fluindo

**Context**: Sprint está no ritmo certo. Você está trabalhando em uma feature de integração com gateway de pagamento.

**Example - Your standup update**:
> "Yesterday I finished the API integration with Stripe. I tested it locally and it's working for the main payment flows. Today I'm going to open a PR and start working on the webhook handler for payment confirmations. No blockers."

**Key Phrases to Notice**:
- "finished the API integration" -- direto, sem rodeios
- "tested it locally" -- adiciona contexto relevante sem ser longo
- "open a PR" -- collocation natural (não "create a PR", embora também funcione)
- "No blockers" -- sempre declare, mesmo quando não há

---

### Scenario 2: Standup com Blocker

**Context**: Você precisa de credenciais de acesso que o time de DevOps ainda não providenciou.

**Example - Your standup update**:
> "Yesterday I worked on setting up the connection pool for the new database. I got the basic configuration done, but I couldn't test it end-to-end. I'm blocked on the staging database credentials - I pinged the DevOps channel yesterday but haven't heard back yet. Today I'll work on the unit tests in the meantime, but I'll need those credentials to move forward with the integration tests. Could someone help me escalate this?"

**Key Phrases to Notice**:
- "worked on setting up" -- `worked on` + gerúndio é muito natural
- "got the basic configuration done" -- `got [something] done` = consegui terminar [algo]
- "I'm blocked on" -- forma padrão para anunciar blocker
- "I pinged the DevOps channel" -- "pinged" = mandei mensagem (gíria tech universal)
- "in the meantime" -- "enquanto isso" - mostra que você não ficou parado
- "Could someone help me escalate this?" -- pede ajuda educadamente

---

### Scenario 3: Standup com Mudança de Plano

**Context**: Apareceu um bug em produção e você teve que mudar de tarefa.

**Example - Your standup update**:
> "Quick heads up - I had to context-switch yesterday. I was working on the caching feature, but we got a critical bug report on the order service - some customers were getting duplicate charges. I spent the afternoon debugging and pushed a hotfix around 6pm. Today I'll monitor the fix in production this morning, and if everything looks stable, I'll go back to the caching feature in the afternoon."

**Key Phrases to Notice**:
- "Quick heads up" -- chama atenção para algo inesperado
- "had to context-switch" -- tech jargon que todos entendem
- "we got a critical bug report" -- `got` = recebemos (informal e natural)
- "spent the afternoon debugging" -- `spent [time] + gerúndio` = passei [tempo] fazendo [algo]
- "pushed a hotfix" -- usar "pushed" para código é natural
- "if everything looks stable" -- condicional simples e prática
- "go back to" -- voltar para (uma tarefa anterior)

---

## 5. Practice Activities

### Activity 1: Build Your Own Standup

**Type**: Writing / Speaking
**Instructions**: Com base no cenário abaixo, escreva sua standup update seguindo a estrutura das 3 perguntas.

**Your scenario**:
> Ontem você fez code review de 3 PRs do time de frontend. Também começou a implementar o endpoint de upload de arquivos, mas ainda não terminou. Hoje você pretende finalizar o endpoint e escrever os testes. Você não tem blockers.

**Write your standup:**
1. Yesterday: _______________
2. Today: _______________
3. Blockers: _______________

**Answer Key**:
> 1. "Yesterday I reviewed three PRs from the frontend team and started working on the file upload endpoint. I didn't finish it yet."
> 2. "Today I'll wrap up the upload endpoint and write the tests for it."
> 3. "No blockers on my end."
>
> **Alternatives also accepted:**
> - "I made progress on the file upload endpoint" (instead of "started working on")
> - "Today I'm going to finish the upload endpoint" (instead of "I'll wrap up")
> - "I'm all good" / "Nothing blocking me" (instead of "No blockers on my end")

---

### Activity 2: Translate Without Translating

**Type**: Translation (natural, not literal)
**Instructions**: Traduza as frases abaixo para inglês natural. Cuidado para NÃO traduzir literalmente.

1. **PT-BR**: "Ontem eu mexi naquele bug do login."
   **Your answer**: _______________

2. **PT-BR**: "Estou esperando o pessoal de infra liberar o acesso."
   **Your answer**: _______________

3. **PT-BR**: "Hoje vou continuar naquela task de refatoração."
   **Your answer**: _______________

4. **PT-BR**: "Tive que parar o que eu estava fazendo para apagar um incêndio em produção."
   **Your answer**: _______________

**Answer Key**:

1. "Yesterday I looked into that login bug." / "Yesterday I worked on that login bug."
   - Evitar: "Yesterday I touched that bug" (literal e estranho)

2. "I'm waiting on the infra team to grant me access." / "I'm blocked on access from the infrastructure team."
   - Evitar: "I'm waiting the people of infra to liberate the access" (tradução literal)

3. "Today I'll continue working on the refactoring task." / "Today I'll pick up where I left off on the refactoring."
   - Evitar: "Today I go to continue in that task" (estrutura do português)

4. "I had to drop what I was doing to put out a fire in production." / "I had to context-switch to handle a production incident."
   - Nota: "put out a fire" funciona em inglês também! É uma expressão válida. "Production incident" é mais formal.

---

## 6. Common Mistakes

| Mistake (What Brazilians often say) | Correct Form | Explanation |
|---|---|---|
| "Yesterday I **make** the deploy" | "Yesterday I **deployed** / **did the deployment**" | Use past tense para ontem. Também: "make the deploy" não é natural -- use o verbo "deploy" diretamente ou "did the deployment". |
| "I **will to finish** the task" | "I **will finish** / **I'll finish** the task" | Depois de "will", use o verbo na forma base (sem "to"). Pense como `async function`: o `await` já resolve, não precisa de `await to resolve`. |
| "I have a **doubt**" | "I have a **question**" | "Doubt" em inglês significa dúvida/desconfiança. Para perguntas, use "question". |
| "I'm **doing** the code review" | "I'm **doing** / **working on** the code review" | Este na verdade está correto! Mas muitos devs evitam por insegurança. Pode usar "I'm reviewing the PR" para ser mais direto. |
| "I **didn't got** the response" | "I **didn't get** the response" | Após "didn't", o verbo volta para a forma base. `didn't` já carrega o passado. |
| "I need **that** DevOps **give** me access" | "I need DevOps **to give** me access" | Em inglês: "need [someone] **to do** [something]". A estrutura é diferente do português. |
| "**Actually** I'm working on..." | "**Currently** I'm working on..." | False cognate! "Actually" = "na verdade". "Atualmente" = "Currently". |
| "I'm going to **do** the tests" | "I'm going to **write/run** the tests" | Seja específico com verbos. "Do the tests" é vago. Use "write tests" (criar), "run tests" (executar), ou "fix tests" (corrigir). |
| "**The** yesterday I finished..." | "Yesterday I finished..." | Dias e advérbios de tempo não levam artigo em inglês. Nada de "the yesterday", "the today". |

---

## 7. Homework / Follow-up

- [ ] **Prática real**: Na sua próxima standup (ou em frente ao espelho), faça seu update em inglês usando os patterns desta aula. Grave um áudio se possível.
- [ ] **Slack practice**: Escreva um standup update assíncrono no formato de mensagem Slack (3 bullet points: did / doing / blockers). Traga para revisão.
- [ ] **Listening**: Assista a este vídeo de standup meeting em inglês e anote 3 frases novas que ouvir: procure "daily standup meeting example" no YouTube.
- [ ] **Vocabulary review**: Revise os phrasal verbs desta aula (look into, pick up, wrap up, spin up, roll back) e tente usar pelo menos 2 deles em contexto real esta semana.

**Next Topic Suggestion**: Module 1, Tópico 2 -- **Slack Etiquette: Writing messages and asking for help**
