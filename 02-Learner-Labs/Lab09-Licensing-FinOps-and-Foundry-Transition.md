# Lab 09 – Licensing, FinOps and Transition to Microsoft Foundry

| | |
|---|---|
| **Duration** | 50 minutes |
| **Topics covered** | Licensing and entitlements, Copilot Credit consumption and cost drivers, pilot-to-enterprise cost modelling, FinOps practices, when to progress to Microsoft Foundry (formerly Azure AI Foundry) |
| **Output** | ABSLI cost model (pilot vs enterprise), FinOps control plan, Foundry decision for three scenarios |

## Before you start
- Lab 07 completed – you need your measured **credits per conversation** (if you couldn't see it, use the trainer's class average).
- File: `03-Lab-Files/finops/ABSLI-Copilot-Cost-Model.xlsx`.

> **Important:** prices, pack sizes and entitlements change. The workbook ships with **illustrative** values. Always confirm against the current *Microsoft Copilot Studio licensing guide* and ABSLI's Microsoft agreement before sharing numbers with stakeholders.

---

## Exercise 1 – Licensing and entitlements (10 min)
1. Open `https://admin.powerplatform.microsoft.com` > **Licensing** > **Copilot Studio** (label may read *Copilot Credits*).
2. Note for the tenant (or observe the trainer's screen):
   - Prepaid capacity purchased and how it is **allocated** per environment
   - Whether a **pay-as-you-go billing policy** (Azure subscription) is linked to any environment
   - Consumption by environment and by agent for the last 30 days
3. Discuss and record in your notes:
   - Which ABSLI users are **makers** (need Copilot Studio authoring access) vs **end users**?
   - How do **Microsoft 365 Copilot** licensed users differ from unlicensed users when they use ABSLI agents in Teams / M365 Copilot? (Check the current licensing guide – some usage by M365 Copilot licensed users may be included, other usage consumes credits.)
   - Which harness does each ABSLI agent use, and does that change how it is billed?

## Exercise 2 – Know your cost drivers (10 min)
Using your Lab 07 monitoring and the activity views, list what consumed credits in your Hub:

| Driver | Example in your Hub | How to reduce |
|---|---|---|
| Agent reasoning turns | Every message to the Hub and each delegated specialist | Fewer hops: route directly, keep instructions short |
| Knowledge retrieval | Servicing / Claims / Grievance guides | Precise descriptions; remove unused sources |
| Tool / connector calls | Dataverse lookup, API calls | Fixed inputs; avoid repeated lookups |
| Workflow runs | Register Claim Intimation | Keep deterministic logic in workflows; avoid AI steps you don't need |
| Evaluations and testing | 3 runs × 12 conversations in Lab 07 | Budget evaluation runs per release; smaller smoke sets in DEV |
| Model choice | Default vs premium reasoning model | Use the smallest model that passes evaluation |

## Exercise 3 – Pilot-to-enterprise cost model (15 min)
1. Open `ABSLI-Copilot-Cost-Model.xlsx` > sheet **Cost Model**.
2. Update the **yellow** inputs:
   - Price per credit, pack size and pack price → from the current licensing guide (trainer provides)
   - **Measured credits per conversation** → your Lab 07 number
   - **Pilot:** 200 servicing staff, 20 conversations per user per month
   - **Enterprise:** 5,000 users, 25 conversations per user per month
3. Read the green outputs: monthly credits, pay-as-you-go vs prepaid cost, cheaper option, annual INR cost, **cost per conversation**.
4. **Sensitivity:** change credits per conversation by ±30% (what happens if you add two more knowledge sources?) and note the annual impact.
5. **Value check:** if a servicing call costs ABSLI ~INR X in staff time (agree X with your partner) and the agent saves 2 minutes per call, does the enterprise scenario pay back? Write the one-line business case.

## Exercise 4 – FinOps control plan (5 min)
Open the **FinOps Controls** sheet. Assign an ABSLI owner and frequency for each control. Add one control of your own.

## Exercise 5 – When to progress to Microsoft Foundry (10 min)
1. Open the **Foundry Decision** sheet. Three ABSLI scenarios are pre-scored:
   - **A – Policy servicing hub** (what you built)
   - **B – Underwriting document extraction across 2 million documents**
   - **C – Claims fraud signals**
2. Review the criteria: custom RAG pipeline, specialised / fine-tuned models, pro-code orchestration, advanced evaluation and red-teaming, network isolation, and low-code ownership.
3. Adjust the 0–3 scores to reflect ABSLI's reality and read the recommendation (Copilot Studio / Hybrid / Foundry-led).
4. Discuss the **hybrid pattern**: keep the user-facing agent in Copilot Studio (Teams, governance, low-code owners) and call a Foundry agent or model endpoint as a tool / connected agent for the specialised part (e.g. document extraction).
5. Write ABSLI's **transition triggers** – the signals that a use case should move or extend into Foundry (e.g. evaluation can't reach target groundedness with standard knowledge; data volume beyond knowledge limits; need for custom model hosting; strict private networking for the data plane).

## Completion criteria
- [ ] Licensing and allocation reviewed; questions recorded.
- [ ] Cost drivers table completed with reductions.
- [ ] Pilot and enterprise cost scenarios calculated, with sensitivity and value check.
- [ ] FinOps owners assigned.
- [ ] Foundry decision and transition triggers recorded for three scenarios.

## Course wrap-up
You built a governed, evaluated, multi-agent ABSLI Customer Care Hub on the Copilot harness, integrated it with Dataverse, an API and a workflow, moved it to UAT through a controlled pipeline, and costed it from pilot to enterprise. Take the templates in `04-Templates` back to the ABSLI CoE as the starting point for your production playbook.
