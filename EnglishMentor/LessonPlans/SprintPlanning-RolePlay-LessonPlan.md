# Sprint Planning — Full Simulation with Team — Role-Play Lesson Plan
**Method**: Role-Play & Simulation (RP)  
**Week**: 5 | **Month**: 2 | **Lesson**: 10/24  
**Level**: Intermediate | **Duration**: 45–60 min

---

## Section 1 — Key Phrases for the Scenario (5 min)

| Phrase | When to use | PT-BR translation |
|--------|-------------|-------------------|
| "I can pick this up" | Volunteering for a task | Eu posso pegar essa |
| "That's outside my wheelhouse" | Politely declining when task doesn't match skills | Isso está fora da minha área |
| "I'd estimate this at [X] story points" | Giving your estimation in planning poker | Eu estimaria isso em [X] pontos |
| "We're pushing a lot into this sprint" | Warning about overcommitment | Estamos colocando muito nessa sprint |
| "Can we break this down further?" | Asking to split a large task | Podemos quebrar isso em partes menores? |
| "That depends on..." | Expressing a condition or blocker | Isso depende de... |
| "I see this as a Medium/High risk" | Flagging potential problems | Vejo isso como risco Médio/Alto |
| "What's the acceptance criteria?" | Asking for task definition clarity | Quais são os critérios de aceite? |
| "This ties into the API work from last sprint" | Connecting to previous work | Isso se conecta com o trabalho de API da sprint passada |
| "I'd need [X] to weigh in on this" | Requesting input from another person | Eu precisaria da opinião do [X] nisso |

---

## Section 2 — Scenario Setup

**Company**: HealthTrack — Healthcare SaaS platform (Node.js, PostgreSQL, React)  
**Team size**: 8 developers, 1 PM, 1 designer  
**Sprint**: Sprint 14, Goal: "Complete patient medication reminders feature + fix critical performance issues"  
**Days in sprint**: 10 working days (2 weeks)  
**Situation**: Monday morning, 10:00 AM. The team is in a sprint planning meeting. Product backlog has 15 items, but the team can realistically complete 7-8. Some items are unclear, some have dependencies, and there's pressure to deliver the medication reminder feature for a client demo.

**Participants**:
1. **Sarah Chen** — Product Manager (leads the meeting)
2. **Marcus Rodriguez** — Tech Lead / Senior Full-Stack Developer
3. **Priya Kapoor** — Frontend Developer (React specialist)
4. **[STUDENT]** — **Backend Developer (Node.js/PostgreSQL)** ← YOU

**Simulation goal**: The student must actively participate in estimating tasks, flag technical concerns, volunteer for appropriate tasks, and help the team commit to a realistic sprint scope without overcommitting.

---

## Section 3 — Guided Role-Play (20 min)

**Sarah Chen (PM)**: Alright everyone, thanks for joining. So, Sprint 14... our main goal is getting the medication reminders feature ready for the CardioClinic demo on the 28th. We also have some performance issues from last sprint that, um, we really need to address. Let's start with the reminders feature. First story: "As a patient, I want to receive SMS notifications 30 minutes before medication time." Marcus, thoughts?

**Marcus Rodriguez (Tech Lead)**: Yeah, so... this one's pretty straightforward on paper, but we need to integrate with Twilio. The SMS service is new for us. I'd say it's a 5-pointer if we're using story points.

**Priya Kapoor (Frontend)**: Do we already have the Twilio account set up? Because last time we integrated a third-party service, procurement took like... three days.

**Sarah Chen (PM)**: Good point. I'll confirm with ops today. Um, [Student's name], you'd be handling the backend integration here, right? What's your take on the complexity?

**[STUDENT]**: ___________  
*(hint: use "I'd estimate..." + mention any technical concerns like API rate limits, error handling, or testing)*

**Marcus Rodriguez (Tech Lead)**: That's fair. And yeah, we should account for, like, retry logic if the SMS fails. Let me add a subtask for that. Okay, next item: "Store medication schedule in database with timezone support." That's backend-heavy. [Student's name]?

**[STUDENT]**: ___________  
*(hint: use "I can pick this up" + mention story point estimate and any dependencies like database migration)*

**Sarah Chen (PM)**: Perfect. So that's a 3, right? Cool. Moving on... oh, this one's a bit vague: "Improve API response time for patient dashboard." We have user complaints that it's loading slowly. Marcus, do we know what's causing it?

**Marcus Rodriguez (Tech Lead)**: We haven't profiled it yet. Could be N+1 queries, could be missing indexes... hard to say without investigation.

**Priya Kapoor (Frontend)**: From my side, the dashboard makes like... six API calls on load. Maybe we could batch some of those?

**[STUDENT]**: ___________  
*(hint: use "Can we break this down?" or suggest investigating first before estimating, flag it as risky)*

**Sarah Chen (PM)**: Right, so... maybe we should have a spike story first? Like, "Investigate patient dashboard performance bottleneck" — 2 story points for investigation, then we estimate the fix in Sprint 15?

**Marcus Rodriguez (Tech Lead)**: Yeah, that makes sense. [Student's name], can you take the investigation story?

**[STUDENT]**: ___________  
*(hint: agree using "I can pick this up" or ask clarifying questions about priority)*

**Sarah Chen (PM)**: Awesome. Okay, next up: "Build admin panel for managing medication templates." This is... pretty big. Priya, you'd handle the UI, and [Student's name], you'd do the CRUD endpoints?

**Priya Kapoor (Frontend)**: Yeah, I'm thinking this is at least an 8. There's a lot of UI work — tables, forms, validation...

**[STUDENT]**: ___________  
*(hint: estimate the backend portion separately, maybe suggest breaking it into smaller stories if it feels too big)*

**Marcus Rodriguez (Tech Lead)**: Hmm, we're at... let me see... 18 story points so far, and we usually do around 25-30 per sprint. But we also have that critical bug from last sprint — the one where patient records aren't saving correctly in Safari.

**Sarah Chen (PM)**: Oh god, yeah. That's blocking our pilot clinic. How big is that fix?

**Marcus Rodriguez (Tech Lead)**: It's a weird one. I tracked it down to a CORS issue, but the fix might have side effects. I'd say... 3 points? [Student's name], if I'm working on the frontend side of this, can you handle any backend changes if we need to adjust the API headers?

**[STUDENT]**: ___________  
*(hint: confirm availability using "Yeah, I can support that" or similar, ask if there's any documentation)*

**Sarah Chen (PM)**: Okay, so we're at 21 points. We have room for maybe two more small items. There's "Add logging for failed medication reminder sends" — that feels like a 2?

**[STUDENT]**: ___________  
*(hint: estimate and say whether you can take it or if it should go to someone else)*

**Marcus Rodriguez (Tech Lead)**: And the last one I want to squeeze in is "Write API documentation for reminders endpoints" — it's a 2, but it's important because the frontend team needs it.

**Priya Kapoor (Frontend)**: Yeah, please. I always end up reading the controller code directly.

**[STUDENT]**: ___________  
*(hint: volunteer if appropriate, or suggest who should do it; developers sometimes forget docs, so you could acknowledge that)*

**Sarah Chen (PM)**: Alright, so final commitment: medication reminders feature, performance investigation, Safari bug, logging, and docs. That's... 25 points. Sound good? Anyone feeling like we're overcommitting?

**[STUDENT]**: ___________  
*(hint: either agree "I think we can handle it" or flag concerns like "We're pushing a lot..." if you think it's risky)*

**Marcus Rodriguez (Tech Lead)**: Cool. Let's do it. I'll create the tickets in Jira after this. Thanks everyone!

---

## Section 4 — Challenge Round (15 min)

### Scenario Variation: Scope Creep During Planning

**Setup**: Same meeting, but Sarah (PM) now adds: *"Oh, one more thing — the CEO wants us to also add email notifications alongside SMS. Just a quick add-on, right?"*

The team is already at 25 story points. Email integration requires:
- Setting up SendGrid or similar
- Designing email templates
- Adding user preferences (email vs SMS)
- Testing email deliverability

**Your task (no script, improvise)**:
1. Estimate the actual complexity of email notifications (it's NOT a quick add-on)
2. Politely push back or negotiate scope without sounding negative
3. Suggest alternatives: move it to Sprint 15, or remove something else
4. Use phrases like "That depends on...", "I see this as medium/high risk", or "We're pushing a lot into this sprint"

**Outcome goal**: The student must successfully communicate that email is not trivial, provide a realistic estimate, and help the team make a data-driven decision without just saying "yes" to avoid conflict.

---

## Section 5 — Post-Simulation Error Clinic (10 min)

### Error 1: Over-committing to avoid conflict
❌ **Wrong**: "Yeah, sure, we can do email too. I'll figure it out."  
✅ **Correct**: "I think email would add at least 5 story points. We're already at 25. Could we prioritize that for Sprint 15?"  
**Why it happens**: Brazilian culture values harmony and saying "yes" to authority. In English-speaking tech teams, it's expected to flag risks early.

---

### Error 2: Using "I think" excessively when estimating
❌ **Wrong**: "I think... maybe... it could be like... 3 points? I think?"  
✅ **Correct**: "I'd estimate this at 3 story points based on similar work we did in Sprint 12."  
**Why it happens**: Trying to sound humble or non-confrontational. In planning meetings, confidence (backed by reasoning) is valued.

---

### Error 3: Not asking for clarification on vague stories
❌ **Wrong**: *[Silently accepts unclear task]*  
✅ **Correct**: "What's the acceptance criteria for this? Do we need to handle edge cases like multiple medications at the same time?"  
**Why it happens**: Fear of looking inexperienced. In reality, asking questions shows you're thinking critically.

---

### Error 4: Estimating tasks outside your expertise
❌ **Wrong**: "Yeah, I can do the React form validation. Probably 2 points."  
✅ **Correct**: "That's outside my wheelhouse. Priya would have a better estimate on the frontend work."  
**Why it happens**: Wanting to be helpful. But giving inaccurate estimates hurts the team. Know your boundaries.

---

### Error 5: Using direct translation of "depende" → "It depends"
❌ **Wrong**: "It depends." *[stops talking]*  
✅ **Correct**: "That depends on whether we already have the Twilio account set up. If not, add 1-2 days for procurement."  
**Why it happens**: In Portuguese, "depende" can stand alone. In English, you must explain *what* it depends on.

---

## Section 6 — Cultural Notes (5 min)

### How sprint planning works in international teams:

1. **Estimation is collaborative, not top-down**: In many Brazilian companies, the PM or Tech Lead assigns points. In US/European agile teams, developers negotiate and often use planning poker. Your voice matters.

2. **Saying "no" or "that's too much" is professional, not rude**: If the scope is unrealistic, senior developers will say "We're overcommitting" directly. This is seen as responsible, not negative.

3. **Asking "why" is encouraged**: If a story seems unnecessary or unclear, asking "What's the user impact?" or "Why is this prioritized over X?" is normal and shows strategic thinking.

4. **Silence is interpreted as agreement**: If you don't speak up during planning, the team assumes you're okay with the scope. You must verbally flag concerns.

5. **"I don't know" is acceptable**: If you can't estimate something, saying "I'd need to spike this first" or "I don't have enough context" is better than guessing.

---

## Section 7 — Homework

### Task 1: Record Your Sprint Planning Contribution (Audio/Video or Written)
Simulate you are in sprint planning for your actual current project (or a fictional one). Pick **3 tasks** from your backlog and:
1. Estimate each task in story points (1, 2, 3, 5, 8)
2. Explain the complexity (e.g., "This is a 5 because it involves database migration and integration testing")
3. Flag any risks (e.g., "This depends on the API being deployed first" or "High risk — we've never used this library before")

**Minimum**: 3 repetitions with different tasks. Practice out loud. Focus on using the key phrases from Section 1.

---

### Task 2: Week 5 Homework
Preparar a estimativa de 3 tasks em inglês (explicando complexidade e riscos).

**Instructions**: 
- Choose 3 real or realistic tasks from backend work
- Write or record yourself explaining:
  - Why you chose that story point estimate
  - What makes it complex (dependencies, new tech, unclear requirements)
  - What risks could delay it
- Use phrases: "I'd estimate...", "This depends on...", "I see this as medium/high risk"

---

**End of Lesson Plan**
