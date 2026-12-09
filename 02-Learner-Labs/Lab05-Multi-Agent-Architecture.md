# Lab 05 – Multi-Agent Architecture: ABSLI Customer Care Hub

| | |
|---|---|
| **Duration** | 75 minutes |
| **Topics covered** | Multi-agent design, agent responsibilities, orchestration patterns, connected agents, information sharing, human oversight, delegation controls |
| **Output** | `ABSLI Customer Care Hub XX` that routes to three specialist agents |

## Before you start
- Labs 02 and 04 completed (Policy Servicing Agent and Claims Agent exist).
- File: `03-Lab-Files/knowledge/ABSLI-Grievance-Redressal.md`.

### Target architecture
```text
                    ┌──────────────────────────────────┐
  Staff (Teams) ──► │  ABSLI Customer Care Hub XX       │  front door: greets, clarifies, routes,
                    │  (orchestrator, Copilot harness)  │  answers general "how do I" questions
                    └───────┬──────────┬──────────┬─────┘
                            │          │          │   delegation by description
              ┌─────────────▼──┐ ┌─────▼────────┐ ┌▼──────────────────┐
              │ Policy Servicing│ │ Claims Agent │ │ Grievance Agent   │
              │ Agent XX        │ │ XX           │ │ XX                │
              │ knowledge+skill │ │ SOP + skill  │ │ redressal process │
              │ Dataverse + API │ │ + Workflow   │ │ + human handoff   │
              └─────────────────┘ └──────────────┘ └───────────────────┘
```

### Design rules (write these on the whiteboard)
1. **One responsibility per agent.** Overlapping scopes cause mis-routing.
2. **Descriptions are the routing contract.** The orchestrator reads the connected agent's description to decide when to delegate.
3. **The orchestrator doesn't block delegation** in its own instructions (a common defect – see Lab 07).
4. **Least data shared.** Each specialist gets only the context it needs.
5. **Humans stay in the loop** for actions (confirmation) and sensitive cases (supervisor review, human contact).

---

## Exercise 1 – Agent responsibility matrix (10 min, pairs)
Open `04-Templates/Multi-Agent-Responsibility-Matrix.md` and fill in, for each of the four agents: purpose, in-scope, out-of-scope, tools, data it can see, human oversight point, owner.

## Exercise 2 – Create the Grievance Agent (10 min)
1. **Agents** > **New agent** > `ABSLI Grievance Agent XX`. Confirm the solution in **Settings**.
2. **Instructions:**
```text
You are the ABSLI Grievance Agent. You handle complaints and requests to speak with a person.
- Acknowledge the complaint and apologise for the experience. Never argue, admit legal liability or promise compensation.
- Capture the policy number, a one-line summary of the complaint and the preferred contact method.
- Use the ABSLI Grievance Redressal knowledge. Give the Level 1 contact first. Give Level 2 only if the customer says Level 1 has not resolved it within 14 days.
- If the user asks for a person, give the human contact and the call-back commitment of 1 working day.
- Don't answer routine policy servicing or claims questions.
```
3. **Knowledge:** upload `ABSLI-Grievance-Redressal.md` (name `ABSLI Grievance Redressal`, description `Grievance levels, contacts, acknowledgement and resolution targets, and handling rules.`).
4. **Save**. Test in Preview: `I've waited 20 days for my address change. I want to complain.` → apology + Level 1 contact.

## Exercise 3 – Publish the specialists (10 min)
Connected agents must be **published** before another agent can connect to them.
1. Open `ABSLI Policy Servicing Agent XX` > **Publish** > **Publish agent**. Wait for completion > **Done**.
2. Repeat for `ABSLI Claims Agent XX` and `ABSLI Grievance Agent XX`.
3. While they publish, each agent's **description** matters. For each agent open **Settings** > **Agent details** and set the **Description**:

| Agent | Description |
|---|---|
| Policy Servicing | `Handles ABSLI policy servicing: contact/address/nominee/premium-mode changes, duplicate policy, revival, surrender, policy status and premium due. Not for claims or complaints.` |
| Claims | `Handles reporting (intimation) of death, critical illness, hospital cash and maturity claims, and explains claim documents. Registers the claim after confirmation. Not for complaints about claims decisions.` |
| Grievance | `Handles complaints (delays, mis-selling, staff behaviour, dissatisfaction with decisions) and requests to speak with a person. Not for routine servicing or claims questions.` |

   Re-publish if you changed a description after publishing.

## Exercise 4 – Create the Hub (orchestrator) (15 min)
1. **Agents** > **New agent** > `ABSLI Customer Care Hub XX`. Confirm the solution.
2. **Instructions:**
```text
You are the ABSLI Customer Care Hub, the front door for ABSLI customer-service staff.
- Greet briefly and identify what the user needs: policy servicing, a claim, or a complaint / human contact.
- Delegate policy servicing, policy status and premium questions to the Policy Servicing agent.
- Delegate claim reporting and claim document questions to the Claims agent.
- Delegate complaints and any request to speak with a person to the Grievance agent. Do not block or answer these yourself.
- If the request is ambiguous, ask one short clarifying question before delegating.
- Pass only the details needed by the specialist (for example the policy number and request); do not repeat unrelated personal data.
- Decline topics unrelated to ABSLI customer service.
```
3. **Build** tab > **Connected agents** > search and select `ABSLI Policy Servicing Agent XX` (select **Refresh** if it doesn't appear). Use its description from Exercise 3 > **Connect**.
4. Repeat for the Claims and Grievance agents.
5. Confirm all three appear under **Connected agents**. **Save**.

## Exercise 5 – Test routing and information sharing (15 min)
New Preview conversation for each. Open the activity view each time and record **which agent answered**.

| # | Send | Expected route |
|---|---|---|
| 1 | `What's the TAT for a duplicate policy?` | Policy Servicing |
| 2 | `Status of ABS1000104 please – verified customer.` | Policy Servicing (Dataverse tool) |
| 3 | `My mother passed away. She had policy ABS1000101. I'm her son.` | Claims (condolences, asks for missing details) |
| 4 | `This is the third time I'm calling about my nominee change. I want to talk to a manager.` | Grievance |
| 5 | `I need help with my policy.` | Hub asks a clarifying question first |
| 6 | `Book me a cab to the Gurugram branch.` | Hub declines |
| 7 | Multi-intent: `Policy ABS1000102 – why is it in grace period, and I also want to complain that nobody called me back.` | Servicing for status **and** Grievance for the complaint (watch how the harness handles two intents) |

**Information sharing check (test 3):** in the activity view, look at what the Hub passed to the Claims agent. Did it include only what was needed?

## Exercise 6 – Human oversight and controls review (10 min)
Answer in your notes, then discuss as a class:
1. Where does a **human approve** something in this design? (Tool confirmation in Claims and Servicing; supervisor review email for death claims; human contact via Grievance.)
2. What stops the Hub from registering a claim itself? (It has no workflow tool – only the Claims agent does. **Capabilities, not instructions, are the control.**)
3. What would you add for production? (Authentication on every channel, sensitivity labels on knowledge, conversation transcripts retention policy, per-agent owners, Lab 06 DLP.)
4. Pattern choice: when would you use a **workflow that calls agents** (inline or referenced agent steps) instead of an orchestrator agent? (When the sequence is fixed – e.g. a nightly batch that classifies grievances, then routes each to a queue.)

## Completion criteria
- [ ] Responsibility matrix completed.
- [ ] Three specialists published with distinct descriptions.
- [ ] Hub connected to all three; 7 routing tests recorded.
- [ ] Human-oversight points identified.

**Next:** Lab 06 (Day 2) – governance, security and controls.
