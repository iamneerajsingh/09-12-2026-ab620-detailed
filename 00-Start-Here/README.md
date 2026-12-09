# ABSLI – Building Enterprise Agents with the Microsoft Copilot Harness in Copilot Studio
### Custom 2-day hands-on lab programme for Aditya Birla Sun Life Insurance (ABSLI) AI CoE

Prepared by: Neeraj Kumar, Microsoft Technical Trainer · Version 1.0 · December 2026

---

## 1. What this package is
A complete, ready-to-run lab kit that takes ABSLI's CoE from a first Copilot-harness agent to a **governed, evaluated, multi-agent solution deployed to UAT and costed for enterprise scale**. All labs build **one connected scenario** – the *ABSLI Customer Care Hub* – so each lab adds to the previous one instead of starting over.

| Folder | Contents | For |
|---|---|---|
| `00-Start-Here` | This overview, agenda, requirement coverage | Everyone |
| `01-Trainer-Guide` | Pre-class tenant setup, per-lab facilitation notes, answer keys, troubleshooting | Trainer / producer |
| `02-Learner-Labs` | Lab 00 – Lab 09 step-by-step guides | Learners |
| `03-Lab-Files` | Knowledge docs, skills, CSV data, OpenAPI file, evaluation set, ALM YAML, cost model | Learners + trainer |
| `04-Templates` | Worksheets that become ABSLI's production playbook | Learners + ABSLI CoE |
| `05-Printable` | Word versions of the learner guide and trainer guide | Everyone |

> **All lab data is fictional.** Policies, customers, claims and contact details were written for training. No real ABSLI processes or customer data are used or required.

## 2. The scenario
ABSLI service staff handle three high-volume request types: **policy servicing**, **claims intimation** and **grievances**. Learners build:

```text
 ABSLI Customer Care Hub (orchestrator)
   ├── Policy Servicing Agent  – knowledge + skill + Dataverse tool + custom API connector
   ├── Claims Agent            – SOP knowledge + skill + workflow (Dataverse write, supervisor review, emails)
   └── Grievance Agent         – redressal process + human hand-off
 … then govern it, evaluate it, publish it to Teams, ship it DEV → UAT, and cost it.
```

## 3. Two-day agenda

**Day 1 – Build**
| Time (IST) | Session | Requirement area |
|---|---|---|
| 09:30–10:00 | Kick-off, ABSLI goals, Copilot harness overview | – |
| 10:00–10:40 | **Lab 00** – Setup and Agent Decision Framework | Decision framework, declarative agents |
| 10:40–11:35 | **Lab 01** – ABSLI Environment Strategy | Environment strategy |
| 11:35–11:50 | Break | |
| 11:50–13:00 | **Lab 02** – Policy Servicing Agent (Copilot harness) | Copilot Studio agents, knowledge, skills, memory, orchestration |
| 13:00–13:45 | Lunch | |
| 13:45–15:05 | **Lab 03** – Enterprise Integrations and APIs | Integrations and APIs |
| 15:05–15:15 | Break | |
| 15:15–16:30 | **Lab 04** – Workflows: Claims Intimation | Workflows (new experience) |
| 16:30–17:30 | Day 1 recap, catch-up buffer, Q&A | |

**Day 2 – Scale, govern and operate**
| Time (IST) | Session | Requirement area |
|---|---|---|
| 09:30–09:45 | Day 1 recap | |
| 09:45–11:00 | **Lab 05** – Multi-Agent Architecture | Multi-agent architecture |
| 11:00–11:15 | Break | |
| 11:15–12:25 | **Lab 06** – Governance, Security and Controls | Governance, security, controls |
| 12:25–13:10 | Lunch | |
| 13:10–14:25 | **Lab 07** – Testing, Monitoring and Evaluation | Testing, monitoring, evaluation |
| 14:25–14:35 | Break | |
| 14:35–15:55 | **Lab 08** – ALM, Deployment and DevOps | ALM, deployment, DevOps |
| 15:55–16:45 | **Lab 09** – Licensing, FinOps and Foundry | Licensing, FinOps, Foundry transition |
| 16:45–17:30 | Wrap-up: ABSLI CoE roadmap, templates hand-over, feedback | |

Lab times are hands-on time. Open each lab with the 5-minute briefing in the trainer guide; the recap and buffer slots absorb it.

## 4. Requirement coverage
### 4.1 The seven detailed requirement areas (ABSLI content table)
| ABSLI requirement | Where covered | Hands-on evidence |
|---|---|---|
| **Multi-Agent Architecture** – specialised agents, responsibilities, orchestration patterns, information sharing, human oversight, controls | Lab 05 (+ Lab 07 regression) | Hub + 3 connected agents, responsibility matrix, 7 routing tests |
| **Enterprise Integrations and APIs** – standard, premium, custom connectors, Dataverse, REST, auth, error handling, async, monitoring, secure connectivity | Lab 03, Lab 04 | Dataverse tables + tool, OpenAPI custom connector (200/202), not-found handling, integration design |
| **Environment Strategy** – Dev/UAT/Prod topology, access and roles, capacity, ownership, separation of duties, lifecycle movement | Lab 01, Lab 08 | Environment worksheet, solution + publisher, pipeline-only promotion |
| **Governance, Security and Controls** – maker/agent governance, DLP, connector governance, identity, least privilege, RAI, human oversight, privacy, compliance, audit | Lab 06 (+ Labs 03–05 design choices) | DLP policy + violation, tool credential inventory, RAI tests, audit search |
| **ALM, Deployment and DevOps** – solutions, dependencies, source control, versioning, pipelines, approval gates, Dev-UAT-Prod, rollback, support handover | Lab 08 | v1.0.1.0 in UAT via approved pipeline, GitHub Actions YAML, rollback + handover docs |
| **Testing, Monitoring and Evaluation** – functional, integration, security, performance, UAT, groundedness, regression, monitoring, adoption, failure analysis, benefits | Lab 07 | 12-case evaluation, regression detected/fixed, Teams validation, failure log, benefits scorecard |
| **Licensing, FinOps and Transition to Azure AI Foundry** | Lab 09 | Cost model (pilot vs enterprise), FinOps controls, Foundry decision matrix |

### 4.2 The broader topic list
| Topic | Lab(s) |
|---|---|
| Agent Decision Framework (when to use what) | 00, 09 |
| Declarative Agents | 00 (decision framework and roadmap note) |
| Copilot Studio Agents (new experience) | 02, 04, 05 |
| Knowledge, Skills, Actions and Memory | 02, 03 |
| Generative Orchestration and Reasoning | 02 (reasoning trace), 05 (delegation) |
| Multi-Agent Architecture | 05 |
| Workflows (new experience) | 04 |
| Enterprise Integrations and APIs | 03 |
| ABSLI Environment Strategy | 01 |
| Governance, Security and Controls | 06 |
| ALM, Deployment and DevOps | 08 |
| Testing, Monitoring and Evaluation | 07 |
| Licensing, FinOps and Transition to Foundry | 09 |

### 4.3 Alignment with Microsoft Learn
Labs extend the patterns in *Create agents with the Microsoft Copilot harness in Microsoft Copilot Studio* (PL-7008) and *Design and build multi-agent solutions with Copilot Studio*, re-written for ABSLI's insurance scenario and extended with environment strategy, DLP, pipelines, CI/CD and FinOps content that the Learn exercises don't cover.

## 5. Learner prerequisites
- Lab account with Copilot Studio access, Environment Maker in **ABSLI-DEV**, Outlook mailbox and Teams.
- Modern browser (Edge/Chrome), pop-ups allowed for `copilotstudio.microsoft.com` and `make.powerapps.com`.
- Optional: Power Platform CLI (pac) for Lab 08 Exercise 6.
- Basic familiarity with Copilot Studio is helpful, not required.

## 6. Conventions used in the labs
- **XX** = your initials in every name.
- ✅ **Checkpoint** = stop and verify before continuing.
- **Path A / Path B** = admin vs maker-only steps in Labs 01, 06, 08, 09.
- Copilot Studio is updated often; if a button label differs slightly, look for the nearest equivalent and tell your trainer.
