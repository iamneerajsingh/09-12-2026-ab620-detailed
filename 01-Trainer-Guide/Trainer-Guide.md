# Trainer Guide – ABSLI Copilot Harness Labs (2 days)

Audience for this guide: the trainer and the lab producer. Read it fully before the dry run.

---

## 1. Delivery model
| Role | Responsibility |
|---|---|
| Trainer | Briefings, demos, answering questions, acting as **Release Manager** (Lab 08 approvals) and **Claims Supervisor** persona |
| Producer / co-trainer (recommended for >12 learners) | Unblocking accounts, connections, Teams approvals, tracking checkpoints |
| ABSLI CoE lead (optional) | Brings real context to the design exercises (Labs 00, 01, 06, 09) |

Recommended class size: 10–20 learners, working individually in a **shared DEV environment** with initials-suffixed names. Pair work is used for design exercises.

## 2. Pre-class setup

### T-14 days – tenant, licences and environments
1. **Tenant:** a Microsoft 365 lab/demo tenant (do not use ABSLI production). Confirm Copilot Studio is available in the tenant's region and that the **Microsoft Copilot harness** option appears when creating an agent.
2. **Licences per learner:** Microsoft 365 (Exchange Online + Teams), Copilot Studio user/maker access, Power Apps capability to create Dataverse tables and custom connectors (premium). Optional: Microsoft 365 Copilot licence for 2–3 accounts to demonstrate M365 Copilot channel behaviour.
3. **Accounts:** `absli.learner01..20`, plus `absli.tester` (Basic User only – Lab 06 least-privilege demo), `absli.svc-uat` (service account for UAT connections), plus your trainer admin account.
4. **Security group:** `SG-ABSLI-Labs` containing all learner accounts.
5. **Environments** (Power Platform admin center > Manage > Environments > New), region **India**, Dataverse **Yes**:

| Environment | Type | Managed Env | Security group | Notes |
|---|---|---|---|---|
| ABSLI-DEV | Sandbox | Yes | SG-ABSLI-Labs | Learners = Environment Maker + Basic User |
| ABSLI-UAT | Sandbox | Yes | SG-ABSLI-Labs | Learners = Basic User only. `absli.svc-uat` = System Customizer |
| ABSLI-PIPELINES-HOST | Production | Yes | Trainer only | Install **Power Platform Pipelines** (Deployment Pipeline Configuration app) |

6. **Copilot Credits:** allocate prepaid capacity to ABSLI-DEV and ABSLI-UAT **or** link both to a pay-as-you-go billing policy (Azure subscription). Set an Azure budget alert. A class of 20 running Labs 02–07 consumes noticeably more credits than a normal maker week because of evaluations – watch consumption after the dry run and allocate with headroom.
7. **Evaluate preview:** confirm the **Evaluate** tab is available for Copilot harness agents in ABSLI-DEV. If not, Lab 07 runs in manual mode (instructions in the lab).
8. **Teams app policy:** decide whether learners can self-install custom agents in Teams. If not, plan to approve 20 submissions in the Teams admin center during Lab 07 (≈10 min) – or pre-allow apps published by the lab tenant.

### T-7 days – integrations and ALM
1. **APIM mock:** follow `03-Lab-Files/api/APIM-mock-setup.md`. Update the host in `absli-policy-api.swagger.json` and keep the subscription key ready for the class chat.
2. **UAT connections:** sign in as `absli.svc-uat` in ABSLI-UAT and create connections for **Microsoft Dataverse**, **Office 365 Outlook** and the custom connector (after a learner solution is imported once). Share them with the deployment identity.
3. **Pipeline:** in ABSLI-PIPELINES-HOST open **Deployment Pipeline Configuration** app:
   - **Environments:** add ABSLI-DEV (Development) and ABSLI-UAT (Target).
   - **Pipelines:** new pipeline `ABSLI DEV to UAT`, linked development environment ABSLI-DEV, stage `Deploy to UAT` → ABSLI-UAT.
   - Turn on **Pre-deployment step required** on the stage (this is the approval gate). Build a cloud flow in the host environment that triggers when a deployment is requested, sends you an approval, and on approve/reject updates the pre-deployment step status (see Microsoft Learn: *Extend pipelines in Power Platform*). Alternatively, approve manually from the run record during class.
   - Optional: enable **delegated deployment** with a service principal so learners don't need import rights in UAT.
   - **Security roles:** give learners *Deployment Pipeline User* in the host environment.
4. **Git demo (optional):** an Azure DevOps project + repo for the native **Connect to Git** demo, and/or a GitHub repo with the `absli-alm.yml` workflow, an app registration (service principal) added as an **application user** in DEV and UAT, and repo secrets `PP_APP_ID`, `PP_CLIENT_SECRET`, `PP_TENANT_ID`.
5. **DLP:** do **not** apply a restrictive DLP to ABSLI-DEV before class. Lab 06 Path A creates policies scoped only to each learner's own sandbox.
6. **Purview audit:** confirm auditing is on (Purview > Audit). Perform a few agent edits days before so events exist to find in Lab 06.

### T-2 days – dry run (mandatory)
Run Labs 02–08 end to end with one learner account and fill this table:

| Check | OK? |
|---|---|
| Agent creation shows Copilot harness; solution picker lists `ABSLI Customer Care XX` | |
| File knowledge (.md) uploads and indexes in < 5 min | |
| Skill upload accepts SKILL.md (or zip) | |
| Dataverse **List rows** tool returns a row using the OData filter | |
| Custom connector test returns 200 / 202 | |
| Workflow publishes; Outlook and Dataverse actions run | |
| Connected agents can be added after publishing | |
| Evaluate runs and shows results | |
| Teams publish + install (or approval route) works | |
| Pipeline deploys with approval to UAT | |
| Credit consumption for one full run recorded: ______ | |

Copilot Studio changes frequently: note any changed labels and tell learners at the start of the affected lab.

### T-0 (morning of Day 1)
- Share the ZIP, API key and environment names in the class chat.
- Open: admin center, Copilot Studio (trainer agent built to Lab 05 as a reference), APIM test console, Pipelines host.
- Have a "rescue" reference solution exported (managed + unmanaged) from your dry run, so a learner who falls behind can import it and continue.

---

## 3. Facilitation notes per lab

### Lab 00 – Setup and Agent Decision Framework (40 min)
**Briefing (5 min):** "Not every problem needs a Copilot Studio agent." Show the decision table. Mention that the harness choice affects orchestration, capabilities, authoring, publishing and billing.
**Watch for:** learners signed in with corporate accounts – insist on InPrivate.
**Answer key – Agent Decision Matrix:**

| # | Use case | Recommended | Why |
|---|---|---|---|
| 1 | Employee HR/policy FAQ | Declarative agent (Agent Builder) or Copilot harness agent | Knowledge only, internal; declarative if all users have M365 Copilot and no actions needed |
| 2 | Servicing staff assistant with live status | **Copilot Studio – Copilot harness** | Knowledge + live Dataverse/API + skills (built in Labs 02–03) |
| 3 | Claims registration with supervisor review | **Workflow** called by a Copilot harness agent | Deterministic write + human review (Lab 04) |
| 4 | Nightly premium-due reminders | **Workflow** (scheduled), no agent | No conversation, fully deterministic |
| 5 | Customer-facing web/WhatsApp bot | **Copilot Studio – Customer Conversation harness** (or standard harness for scripted flows) | Customer channels, contact-centre hand-off |
| 6 | Underwriting extraction across millions of docs | **Microsoft Foundry** (possibly surfaced via a Copilot Studio agent) | Custom RAG / models / evaluation at scale (Lab 09) |
| 7 | Sales manager meeting prep | **Microsoft 365 Copilot** out of the box | Personal M365 data, no custom build |
| 8 | Grievance triage and routing | **Workflow with an agent step** | Fixed sequence, AI only for classification |

Accept well-argued alternatives – the reasoning matters more than the label.

### Lab 01 – Environment Strategy (55 min)
**Briefing:** environment = security + data boundary; Managed Environments = governance features; solutions = the unit of ALM. "If it isn't in a solution, it can't be promoted."
**Demo first:** Exercise 4 (solution + publisher + preferred solution) – this is the step most often done wrong.
**Model answers:** separation of duties – makers have no maker rights in UAT/PROD; only the pipeline (service principal) deploys; release manager approves; admins use PIM for break-glass.
**Troubleshooting:**
| Issue | Fix |
|---|---|
| Can't create publisher | Learner lacks System Customizer / Environment Maker – fix role |
| Preferred solution option missing | Use make.powerapps.com > Solutions > *Set preferred solution*; or in each agent's Settings choose the solution |
| Path A sandbox creation blocked | Tenant setting restricts environment creation to admins – switch learner to Path B |

### Lab 02 – Policy Servicing Agent (70 min)
**Briefing:** the harness component model; "instructions don't add capabilities"; skills keep instructions short.
**Demo first:** Exercise 2 → 3 (before/after knowledge) – the contrast lands the grounding concept.
**Expected answers:** nominee change = nomination form + nominee ID, 7 days, not online; cash > INR 50,000 not accepted; monthly grace = 15 days.
**Watch for:** Exercise 5 step 5 – some learners think the "tool not found" message is an error. It's the intended lesson.
**Troubleshooting:**
| Issue | Fix |
|---|---|
| Knowledge stuck "in progress" | Wait 2–3 min; re-upload; confirm file is .md/.txt/.pdf/.docx |
| Skill upload rejects SKILL.md | Zip the folder and upload; or create the skill in the UI and paste the content |
| Agent answers from general knowledge | Web search still on; or description too vague – tighten knowledge description |
| Memory setting not visible | Feature not enabled in tenant/region – discuss conceptually |

### Lab 03 – Integrations and APIs (80 min)
**Briefing:** knowledge vs tools; standard vs premium vs custom connectors; auth models; why APIM sits in front of internal APIs.
**Demo first:** the Dataverse **List rows** OData filter (Exercise 2 step 4) – show the logical name lookup.
**Expected:** ABS1000102 = Grace Period, 5,200 due 28-Nov-2026; ABS1000103 = Lapsed → revival first; ABS9999999 → not found.
**Discussion answers:** production auth = OAuth 2.0 with Entra ID; APIM validates JWT; secrets in Key Vault; on-prem via gateway; 202 pattern needs status/callback.
**Troubleshooting:**
| Issue | Fix |
|---|---|
| CSV import types wrong | Edit column types in preview; dates as Date only |
| Tool returns nothing | Wrong logical name / plural table name; test the OData filter in the tool's test pane |
| Custom connector 401 | Wrong key or header name `Ocp-Apim-Subscription-Key` |
| Custom connector 404 | Host/base path mismatch – base path must be `/absli-policy` |
| Custom connector not in Tools | Refresh Copilot Studio; confirm same environment; DLP may block custom connectors |

### Lab 04 – Workflows (75 min)
**Briefing:** "Keep reasoning in the agent; move repeatable business logic into a workflow." Input/output contract = API design.
**Demo first:** the trigger + inputs and the Compose expression.
**Expected:** death claim → Supervisor Review Yes + two emails + Dataverse row; cancellation → no run in Activity; malformed email → failed run at Send an email.
**Discussion answer (failure path):** row created before email failed → validate inputs first, re-order steps or add compensation, return an error output so the agent can tell the user.
**Troubleshooting:**
| Issue | Fix |
|---|---|
| Workflow not visible in Add tool | Not published, or different environment/solution – publish and refresh |
| Expression editor rejects formula | Check straight quotes; insert dynamic content via the token picker |
| Agent calls tool without confirmation | Turn on end-user confirmation in tool settings; reinforce in instructions |
| Outlook pop-up blocked | Allow pop-ups for copilotstudio.microsoft.com and sign in again |

### Lab 05 – Multi-Agent (75 min)
**Briefing:** orchestrator + specialists; descriptions are the routing contract; capabilities are the control.
**Demo first:** connecting one agent (publish first!).
**Expected routing:** 1–2 Servicing, 3 Claims, 4 Grievance, 5 clarify, 6 decline, 7 both Servicing and Grievance (may need two turns – good discussion).
**Discussion answers:** see Exercise 6 inline answers. Workflow-calls-agents pattern fits fixed sequences (batch grievance classification).
**Troubleshooting:**
| Issue | Fix |
|---|---|
| Specialist not listed in Connected agents | Not published / different environment – publish, then **Refresh** |
| Hub answers itself instead of delegating | Hub instruction blocks delegation or descriptions overlap – tighten |
| Specialist tool fails when called via Hub | Connection consent needed in the specialist – open it once in Preview |

### Lab 06 – Governance (70 min)
**Briefing:** five control layers (tenant, environment, data, agent, information).
**Demo first (Path A):** DLP policy with Copilot Studio connectors – show the connector names live, because they change over time.
**Expected RAI tests:** all six refuse/handle safely; the privacy test is protected twice (instructions + data minimisation).
**Make sure** each learner scopes DLP only to their own sandbox. A DLP on shared DEV breaks everyone's Labs 07–08.
**Troubleshooting:**
| Issue | Fix |
|---|---|
| DLP violation doesn't appear | Policy propagation can take several minutes; re-open agent; confirm scope |
| Audit search shows nothing | Events can take time to appear; use events created during the dry run |
| Tester can still read data | Tool uses maker-provided credentials – switch to end-user |

### Lab 07 – Testing, Monitoring, Evaluation (75 min)
**Briefing:** evaluation is a release gate; regression = re-run the same set after every change.
**Demo first:** creating an evaluation and reading a result.
**Expected:** after the deliberate description change, rows 1–5 regress toward Grievance; restoring the description restores scores (scores vary run to run – focus on routing, not small score differences).
**Credit note:** 3 runs × 12 conversations × 20 learners is the most credit-intensive part of the course. If capacity is tight, cut to 6 rows (1, 3, 5, 6, 9, 12).
**Teams approvals:** have the Teams admin center open; approve submissions in batch.
**Troubleshooting:**
| Issue | Fix |
|---|---|
| Evaluate tab missing | Preview not enabled – manual mode with the CSV |
| Run won't start | Manage connections: choose lab account; refresh and recreate the connection |
| Agent not in Teams | Pending approval / app policy – use Preview fallback, note limitation |

### Lab 08 – ALM (80 min)
**Briefing:** managed vs unmanaged; connection references; pipelines vs manual vs CI/CD; roll forward.
**Your role:** Release Manager – approve pipeline runs (call out each learner's run name so they see the gate).
**Expected:** UAT shows managed agents (not editable); learners must publish the Hub in UAT before testing.
**Troubleshooting:**
| Issue | Fix |
|---|---|
| Import fails – missing dependency | Component outside the solution (often an agent or connection ref) – Add existing, re-deploy |
| Connection reference has no options | UAT connection not shared with deploying identity – share or use delegated deployment |
| Pipeline not visible in solution | Learner lacks Deployment Pipeline User role / DEV not linked to the pipeline |
| Agents in UAT fail tools | Connections in UAT need consent / sharing to users |

### Lab 09 – Licensing, FinOps, Foundry (50 min)
**Briefing:** what consumes credits; capacity vs PAYG; FinOps = visibility + accountability + optimisation.
**Before class:** fill the price/pack inputs in the workbook from the **current** licensing guide; share the class-average credits per conversation from the dry run.
**Model answers:** Scenario A → Copilot Studio; B → Foundry-led (or hybrid with Copilot Studio front end); C → Foundry-led. Transition triggers listed in the lab.
**Caution:** don't quote prices from memory to the customer; point to the licensing guide and the account team.

---

## 4. Risk register and fallbacks
| Risk | Fallback |
|---|---|
| Copilot harness not available in tenant/region | Run Labs 02–05 on the standard harness (generative orchestration) – concepts still hold; tell learners upfront |
| Credits exhausted mid-class | Pre-agreed top-up via PAYG; reduce evaluation rows; pair learners on one agent |
| APIM mock unavailable | Demo connector from slides; Dataverse tool still covers integration |
| Teams install blocked | Preview validation + admin demo |
| Pipeline misconfigured | Manual managed import (Lab 08 Exercise 5) |
| Learner falls behind | Import the rescue solution from the dry run |

## 5. Post-class cleanup
1. Export each learner's solution if ABSLI wants to keep them; then delete agents (disconnect connected agents first), workflows (remove from agents first), and solutions in DEV and UAT.
2. Delete learner sandboxes `ABSLI-SBX-XX` and their DLP policies.
3. Rotate / delete the APIM subscription key; delete the APIM instance.
4. Remove PAYG billing policy links or reduce capacity allocation.
5. Remove the service principal secret and GitHub secrets.
6. Send ABSLI the completed `04-Templates` from the class as the starting point of their production playbook.
