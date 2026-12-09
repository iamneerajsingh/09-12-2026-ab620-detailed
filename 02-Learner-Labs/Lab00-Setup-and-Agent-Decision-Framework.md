# Lab 00 – Lab Setup and the Agent Decision Framework

| | |
|---|---|
| **Duration** | 40 minutes |
| **Topics covered** | Agent Decision Framework (when to use what), Declarative agents vs Copilot Studio, harness choice |
| **Output** | Signed-in lab accounts, downloaded lab files, a completed *ABSLI Agent Decision Matrix* |

## Scenario
ABSLI's AI Centre of Excellence wants to build an **ABSLI Customer Care Hub**: a set of agents that help service staff (and later customers) with policy servicing, claims intimation and grievances. Before building, the team must decide *which* Microsoft agent technology fits each use case.

> All data in these labs (policies, customers, claims, contacts) is **fictional**. Never paste real customer data into a lab environment.

## Naming convention (use it in every lab)
Replace **XX** with your initials, e.g. `NK`. Every asset you create ends with your initials so that 20 people can work in one shared environment without clashes.

| Asset | Name |
|---|---|
| Solution | `ABSLI Customer Care XX` |
| Agents | `ABSLI Policy Servicing Agent XX`, `ABSLI Claims Agent XX`, `ABSLI Grievance Agent XX`, `ABSLI Customer Care Hub XX` |
| Workflow | `Register Claim Intimation XX` |
| Dataverse tables | `ABSLI Policy XX`, `ABSLI Claim XX` |

---

## Exercise 1 – Sign in and confirm access (10 min)

1. Open an **InPrivate / Incognito** browser window (avoids mixing with your corporate account).
2. Go to `https://copilotstudio.microsoft.com` and sign in with the **lab account** your trainer gave you.
3. In the upper-right corner select the **Environment** picker and choose **ABSLI-DEV** (your trainer will confirm the exact name).
4. On the **Home** page confirm that you can see both **Agent** and **Workflow** options.
5. Open a second tab at `https://make.powerapps.com`, confirm the same environment is selected, and select **Solutions** in the left pane. You should see the list of solutions without an error.
6. Open a third tab at `https://teams.microsoft.com` and sign in with the same lab account (needed in Lab 05/07).

✅ **Checkpoint:** you can open Copilot Studio, Power Apps and Teams with the lab account in the ABSLI-DEV environment.

> If you see "You don't have permission" or no Agent option, tell your trainer now – it is a licence or security role issue that is fixed centrally.

## Exercise 2 – Download the lab files (5 min)

1. Download the lab ZIP from the link your trainer shares and extract it to `Documents\ABSLI-Labs`.
2. Confirm you can see `03-Lab-Files` with these folders: `knowledge`, `skills`, `data`, `api`, `evaluation`, `alm`, `finops`.
3. Open `03-Lab-Files/knowledge/ABSLI-Policy-Servicing-Guide.md` in Notepad and skim the TAT table. You will ground your first agent on it in Lab 02.

## Exercise 3 – Agent Decision Framework (25 min, pairs)

### 3.1 Understand the options
Read the table below with your partner.

| Option | What it is | Best when | Think twice when |
|---|---|---|---|
| **Microsoft 365 Copilot (out of the box)** | Chat over the user's own M365 data | Personal productivity: summarise, draft, find | You need a process, a system of record or customers |
| **Declarative agent (Agent Builder in M365 Copilot / Microsoft 365 Agents Toolkit)** | Instructions + knowledge (+ simple actions) running inside M365 Copilot's orchestrator | A focused knowledge helper for licensed M365 Copilot users; minimal governance overhead | You need workflows, Dataverse, multi-agent, customer channels or full ALM |
| **Copilot Studio – Microsoft Copilot harness** | Goal-driven agent that reasons across instructions, knowledge, tools, skills, MCP servers and connected agents | Employee-facing agents that must combine knowledge with live systems and actions | You need fixed, scripted dialogues for every turn |
| **Copilot Studio – Customer Conversation harness** | Harness designed for customer-facing conversations | Customer service on web, WhatsApp, contact centre | Internal employee use cases |
| **Copilot Studio – standard harness (topics)** | Classic topic/trigger-based authoring with generative orchestration | Highly scripted, regulated dialogues; existing classic bots | New open-ended agents |
| **Copilot Studio Workflows** | Deterministic, auditable automation (connectors, approvals, agents as steps) | Anything that must produce the same result every time: registration, notifications, approvals | Open-ended reasoning |
| **Microsoft Foundry (formerly Azure AI Foundry)** | Pro-code platform for models, custom RAG, orchestration and evaluation | Custom models, large-scale RAG, specialised orchestration, deep evaluation | A low-code team needs to own and change the solution |

> **Declarative agents note:** at the time of writing, declarative agents remain available through Agent Builder and the Microsoft 365 Agents Toolkit. Check the current Microsoft 365 roadmap before committing a long-term design; the decision questions below still apply.

### 3.2 Decide for ABSLI
1. Open `04-Templates/Agent-Decision-Matrix.md`.
2. For each of the 8 ABSLI use cases, answer the 6 decision questions (Who are the users? Is the output deterministic? Does it need live systems? Does it act? Is it customer-facing? Is pro-code control needed?).
3. Choose a technology and write a one-line reason.
4. Be ready to share **one** decision and your reason with the class.

✅ **Checkpoint:** your matrix has a technology choice for all 8 use cases.

## What you achieved
- Your lab account and environment work.
- You can explain when to use M365 Copilot, a declarative agent, each Copilot Studio harness, workflows, or Foundry.

**Next:** Lab 01 – design the ABSLI environment strategy and create your solution.
