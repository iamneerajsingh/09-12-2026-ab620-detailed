# Lab 01 – ABSLI Environment Strategy

| | |
|---|---|
| **Duration** | 55 minutes |
| **Topics covered** | Environment topology (Dev / Test-UAT / Prod), access and roles, capacity and prerequisites, ownership, separation of duties, controlled lifecycle movement, solution and publisher setup |
| **Output** | A completed *ABSLI Environment Strategy* worksheet and your own solution `ABSLI Customer Care XX` |

## Before you start
- Lab 00 completed.
- Two paths exist in this lab. **Path A** is for learners with Power Platform admin rights in the lab tenant. **Path B** is for everyone else (read-only views + design). Your trainer will tell you which path applies. Both paths complete Exercises 1, 4 and 5.

---

## Exercise 1 – Design the environment topology (15 min)

1. Open `04-Templates/Environment-Strategy-Worksheet.md`.
2. Complete **Section A – Topology** using this recommended baseline, then adjust for ABSLI:

| Environment | Type | Purpose | Managed Environment? | Who can make? | Data |
|---|---|---|---|---|---|
| ABSLI-DEV | Sandbox (or Developer per maker) | Build and unit test | Yes | Makers (Environment Maker role) | Fictional / masked |
| ABSLI-UAT | Sandbox | Integration, security and user acceptance testing | Yes | Nobody – deploy only via pipeline | Masked copy |
| ABSLI-PROD | Production | Live agents | Yes | Nobody – deploy only via pipeline | Real |
| ABSLI-PIPELINES-HOST | Production | Hosts Power Platform Pipelines and deployment history | Yes | Release managers only | Metadata only |
| Default | Default | Personal productivity only | Yes (with strict DLP) | Everyone | Not for business agents |
<img width="1172" height="428" alt="image" src="https://github.com/user-attachments/assets/9bbbe524-cf69-4316-9f13-0e568c95fc19" />


3. In **Section B – Access and roles**, map each ABSLI role to environment security roles. Use this starter:

| ABSLI role | DEV | UAT | PROD |
|---|---|---|---|
| Agent maker (CoE developer) | Environment Maker + Basic User | Basic User (test only) | None |
| Tester / business UAT user | Basic User | Basic User | None |
| Release manager | System Customizer | Deployment pipeline administrator | Deployment pipeline administrator |
| Platform admin | System Administrator | System Administrator | System Administrator (break-glass, PIM) |
| End user | – | – | Access via published channel only |
<img width="2483" height="1153" alt="image" src="https://github.com/user-attachments/assets/c566dc89-4d6f-41c9-95b0-d3505c64c0ae" />
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/0bb83b54-2e1f-4a0a-88f7-f9bcb90cf677" />

4. In **Section C – Separation of duties**, write one sentence answering: *"Who can change an agent in PROD, and how?"* (Expected answer: nobody edits PROD directly; changes flow DEV → UAT → PROD through an approved pipeline run.)

## Exercise 2 – Explore environments in the admin center (10 min)

**Path A and Path B**
1. Open `https://admin.powerplatform.microsoft.com` and sign in with your lab account.
2. Select **Manage** > **Environments**.
3. Find **ABSLI-DEV** and select it. Note the following on the details page and record them in Section D of the worksheet:
   - **Type** (Sandbox / Production / Developer)
   - **Region** (India)
   - **Managed Environment** (Yes / No)
   - **Security group** (the Entra ID group that limits who can access the environment)
   - **Dataverse** URL
4. If you can, open **Environment groups** (under **Manage**) and note whether ABSLI environments are grouped. Groups let admins apply rules (sharing limits, AI settings) to many environments at once.

**Path A only (admin rights)**
5. Select **+ New**. Enter: Name `ABSLI-SBX-XX`, Region **India**, Type **Sandbox**, **Add a Dataverse data store** = Yes, Security group = the class group your trainer names. Select **Save**. (Creation takes a few minutes; continue with Exercise 3.)
6. When the environment is ready, open it and select **Enable Managed Environments**. Review (do not change yet) **Limit sharing**, **Solution checker enforcement** and **Usage insights**. Select **Enable**.

> **Why Managed Environments?** They add the governance controls (sharing limits, maker welcome content, solution checker enforcement, pipelines) that ABSLI needs in UAT and PROD.

## Exercise 3 – Capacity and prerequisites (10 min)

1. In the admin center select **Licensing** (or **Resources** > **Capacity** in older views).
2. Open **Copilot Studio** / **Copilot Credits** and find how much capacity is allocated to **ABSLI-DEV**. Record it in Section E.
3. Open **Dataverse** capacity and note Database / File / Log usage for ABSLI-DEV.
4. In Section E, list the prerequisites ABSLI must have before a PROD launch:
   - Copilot Credit capacity or a pay-as-you-go billing policy linked to PROD
   - Dataverse capacity for logs, conversation transcripts and tables
   - Entra ID security groups per environment
   - Service accounts / service principals for pipeline deployment and production connections
   - DLP policies assigned (Lab 06)

## Exercise 4 – Create your solution and publisher (15 min)

All your work in Labs 02–08 lives in **one solution** so that it can be moved to UAT in Lab 08.

1. Go to `https://copilotstudio.microsoft.com`, confirm **ABSLI-DEV** is selected.
2. In the left navigation select **… (More)** > **Solutions**. (This opens the Solutions area; it may open Power Apps in a new tab – that is expected.)
3. Select **+ New solution**.
4. **Display name:** `ABSLI Customer Care XX`. **Name:** auto-fills (`ABSLICustomerCareXX`).
5. Next to **Publisher**, select **+ New publisher**:
   - Display name: `ABSLI Training XX`
   - Name: `absliTrainingXX`
   - **Prefix:** `absxx` (lowercase, your initials) – every table and column you create will start with this prefix.
   - Select **Save**.
6. Select your new publisher in the drop-down. **Version:** `1.0.0.0`. Select **Create**.
7. Set it as your **preferred solution**: in the Solutions list select **Set preferred solution** (top bar) > choose `ABSLI Customer Care XX` > **Apply**. New agents and workflows you create now go into this solution automatically.

✅ **Checkpoint:** the solution appears in the list with version 1.0.0.0 and your publisher prefix.

## Exercise 5 – Lifecycle movement rules (5 min)
In Section F of the worksheet, write the promotion rules for ABSLI. Starter:
1. Only **managed** solutions are deployed to UAT and PROD.
2. Every deployment goes through a pipeline with an **approval gate** (Lab 08).
3. Production connections use **service accounts**, not personal accounts.
4. Each release increments the solution version (major.minor.build.revision).
5. A release cannot go to PROD without a signed UAT and evaluation report (Lab 07).

## What you achieved
- Designed ABSLI's environment topology, roles and separation of duties.
- Inspected environment, capacity and Managed Environment settings.
- Created the solution and publisher that will carry your agents through the lifecycle.

**Next:** Lab 02 – build your first Copilot harness agent.
