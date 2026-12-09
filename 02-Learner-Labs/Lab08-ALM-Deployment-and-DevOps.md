# Lab 08 – ALM, Deployment and DevOps

| | |
|---|---|
| **Duration** | 80 minutes |
| **Topics covered** | Solutions and dependencies, connection references, versioning, solution checker, managed vs unmanaged, Power Platform Pipelines, approval gates, Dev → UAT → Prod promotion, source control (Git / GitHub Actions / pac CLI), rollback, support handover |
| **Output** | Version 1.0.1.0 of your solution deployed to ABSLI-UAT, release notes, rollback plan and support handover |

## Before you start
- Labs 01–07 completed.
- Your trainer has set up **ABSLI-UAT** and a pipeline **ABSLI DEV to UAT** (see the trainer guide). Path A/B: if pipelines are not configured, use **Exercise 5 (manual import)** instead of Exercise 4.
- Files: `03-Lab-Files/alm/*`.

---

## Exercise 1 – Inspect the solution and its dependencies (15 min)
1. `https://make.powerapps.com` > ABSLI-DEV > **Solutions** > open `ABSLI Customer Care XX`.
2. Select **All** in the object list and confirm you see:
   - 4 agents (Hub, Policy Servicing, Claims, Grievance) and their components
   - 1 workflow `Register Claim Intimation XX`
   - 2 tables `ABSLI Policy XX`, `ABSLI Claim XX`
   - Custom connector `ABSLI Policy API XX` (if you built it)
   - **Connection references** (Dataverse, Office 365 Outlook, custom connector)
3. Anything missing? Select **Add existing** > choose the type > add it. (Common miss: an agent created before the preferred solution was set.)
4. Select the Hub agent > **…** > **Advanced** > **Show dependencies**. Note what the Hub depends on (connected agents). Why does that matter for deployment order? (All four agents must travel together in the same solution or the import fails.)
5. Open **Connection references**. Note each one's connector. These are the "sockets" that get re-wired to UAT service-account connections at deployment.

## Exercise 2 – Quality gate: solution checker (5 min)
1. In the solution, select **Solution checker** > **Run**.
2. When complete, **View results**. Record any high/medium issues in your release notes. Managed Environments can be set to **block** imports with critical checker issues – that is an ABSLI UAT/PROD gate.

## Exercise 3 – Version the release (5 min)
1. Solutions list > select your solution > **…** > **Settings** (or **Edit**) > **Version** `1.0.1.0` > **Save**.
2. Open `04-Templates/Release-Notes-Template.md` and fill: version, changes (Labs 02–07), evaluation run reference (Lab 07), checker result, known issues.

> **ABSLI versioning convention:** `major.minor.build.revision`. Major = breaking change / new agent; minor = new capability; build = fixes; revision = hotfix.

## Exercise 4 – Deploy to UAT with Power Platform Pipelines (20 min)
1. In the solution, select **Pipelines** (left pane of the solution) – or in Copilot Studio, **Solutions** > your solution > **Pipelines**.
2. Choose the pipeline **ABSLI DEV to UAT** > stage **Deploy to UAT** > **Deploy here**.
3. **Deployment settings:** the wizard lists connection references. For each, select the **UAT service-account connection** your trainer named (never your personal connection).
4. **Deployment notes:** paste your release notes summary.
5. Select **Deploy**. The stage is configured with a **pre-deployment approval** – the status shows *Pending approval*. Tell your trainer (acting as **Release Manager**), who approves it.
6. Watch the status change to *Deploying* then *Succeeded*. If it fails, open the run details and read the error (common: missing dependency, connection not shared with the deploying identity).
7. Open `https://copilotstudio.microsoft.com` > switch to **ABSLI-UAT** > confirm your four agents exist. Notice you **cannot edit** them – they are **managed** and UAT is deploy-only.
8. Publish the Hub in UAT and run **three** smoke tests (one per specialist). Record results in the release notes.

## Exercise 5 – Manual path (if no pipeline) (15 min)
1. Solutions > your solution > **Export solution** > **Publish** > **Next** > Version `1.0.1.0` > **Managed** > **Export**. Download the ZIP.
2. Switch to ABSLI-UAT (trainer gives you import rights for this exercise) > **Solutions** > **Import solution** > select the ZIP > **Next**.
3. Map **connection references** to UAT connections > **Import**.
4. Validate as in Exercise 4 steps 7–8.

> Manual import works, but it has **no approval gate and no deployment history** – that's why ABSLI should standardise on pipelines (or GitHub/Azure DevOps).

## Exercise 6 – Source control and CI/CD (15 min, trainer demo + walkthrough)
1. **Git integration (native):** the trainer shows **Solutions** > **Connect to Git** for an environment (currently Azure DevOps Git repos; check docs for GitHub support status). Each maker commits changes from the solution; the repo shows agent, workflow and table definitions as files.
2. **GitHub Actions:** open `03-Lab-Files/alm/github-actions-absli-alm.yml` and walk through the three jobs:
   - `export-from-dev` – exports and **unpacks** the solution into `src/` and commits it (source of truth).
   - `build-managed` – packs a **managed** solution from source (what was reviewed is what gets deployed).
   - `deploy-to-uat` – uses a GitHub **Environment** `UAT` with **required reviewers** = the approval gate, then imports.
   Identify where the service principal secrets live (repo secrets) and why an **application user** in each environment is required.
3. **pac CLI:** open `pac-cli-cheatsheet.md` and run (if pac is installed on your machine):
```powershell
pac auth create --name absli-dev --environment <ABSLI-DEV URL>
pac solution list
pac solution export --name ABSLICustomerCareXX --path .\out\ABSLICustomerCareXX.zip
pac solution unpack --zipfile .\out\ABSLICustomerCareXX.zip --folder .\src\ABSLICustomerCareXX
```
   Open the `src` folder and find your Hub agent's files. That is what reviewers see in a pull request.
4. **Deployment settings file:** open `deploymentSettings.UAT.sample.json` – this is how a pipeline maps connection references and environment variables per stage without human clicks.

## Exercise 7 – Rollback and support handover (10 min)
1. **Rollback plan.** In `04-Templates/Release-Notes-Template.md` complete the rollback section. Discuss these options with your trainer:
   - **Roll forward (preferred):** fix in DEV, bump to 1.0.2.0, redeploy through the pipeline.
   - **Redeploy previous artifact:** pipelines keep deployment history and artifacts; redeploy the last good version where your pipeline configuration allows it.
   - **Uninstall and reinstall:** last resort – deleting a managed solution **deletes its tables and data** in that environment.
   - **Agent-level fast stop:** unpublish / remove the channel or block the agent in the admin center while you fix it.
2. **Support handover.** Fill `04-Templates/Support-Handover-Template.md`: owners, L1/L2/L3 contacts, runbook for common failures (from your Failure Analysis Log), monitoring links, credit budget owner, DLP exceptions, known issues.

## Completion criteria
- [ ] All components and connection references in the solution; dependencies understood.
- [ ] Solution checker run and recorded.
- [ ] Version 1.0.1.0 deployed to UAT through the pipeline with an approval (or manual path).
- [ ] UAT smoke tests passed.
- [ ] CI/CD YAML walked through; source files located.
- [ ] Rollback plan and support handover completed.

**Next:** Lab 09 – licensing, FinOps and transition to Foundry.
