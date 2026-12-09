# Lab 04 – Workflows (New Experience): Claims Intimation

| | |
|---|---|
| **Duration** | 75 minutes |
| **Topics covered** | Workflows (new experience), deterministic vs reasoning, input/output contracts, Dataverse writes, conditions, human oversight, error handling, asynchronous response, workflow as an agent tool, end-user confirmation |
| **Output** | Workflow `Register Claim Intimation XX` and agent `ABSLI Claims Agent XX` that uses it |

## Before you start
- Lab 03 completed (`ABSLI Claim XX` table exists).
- Files: `03-Lab-Files/knowledge/ABSLI-Claims-SOP.md`, `03-Lab-Files/skills/claim-intake-triage/SKILL.md`.
- Your lab mailbox is available (Outlook on the web).

### Why a workflow here?
Registering a claim **must** happen the same way every time: same reference format, same table, same supervisor rule. That is deterministic business logic, so it belongs in a **workflow**. The agent keeps the **reasoning** (empathy, collecting details, explaining documents).

### The contract
| Direction | Name | Type | Description |
|---|---|---|---|
| Input | Policy Number | Text | ABSLI policy number exactly as given by the user, e.g. ABS1000107. Do not guess. |
| Input | Claimant Name | Text | Full name of the person reporting the claim. |
| Input | Relationship | Text | Claimant's relationship to the life assured, e.g. Self, Spouse, Son, Daughter. |
| Input | Claim Type | Text | One of: Death, Critical Illness, Hospital Cash, Maturity. |
| Input | Date of Event | Text | Date of the event as the user stated it. |
| Input | Contact Email | Text | Claimant's email address. Do not guess or infer this value. |
| Output | Claim Reference | Text | Generated reference CLM-YYYYMMDD-NNNN |
| Output | Supervisor Review | Text | Yes / No |
| Output | Status | Text | Registered |

---

## Exercise 1 – Create the workflow and trigger (15 min)
1. In Copilot Studio select **Workflows** in the left navigation > **New workflow**.
2. Select the **Start** trigger on the canvas. In the right panel set **Trigger type** = **When an agent calls the workflow**.
3. Confirm the canvas shows the trigger and a connected **Respond to the agent** action. Add **Respond to the agent** after the trigger if it's missing.
4. Select the workflow name (top left) and rename it `Register Claim Intimation XX`. **Save**.
5. Select the trigger > **+ Add an input** six times and create the six inputs from the contract table above (Type **Text**, exact names and descriptions). **Save**.

## Exercise 2 – Generate the claim reference (10 min)
1. Select **+** between the trigger and **Respond to the agent** > search `Compose` > add **Compose** (Data Operation). Rename it `Claim Reference`.
2. In **Inputs**, open the expression editor (**fx**) and enter:
```text
concat('CLM-', formatDateTime(utcNow(), 'yyyyMMdd'), '-', substring(string(rand(1000, 9999)), 0, 4))
```
3. Select **Add** / **OK**, then **Save**.

> In production the reference would come from the claims system or a Dataverse autonumber column. Discuss why generating it in the workflow is fine for a lab but not for production (collisions, audit).

## Exercise 3 – Write the claim to Dataverse (10 min)
1. Select **+** after **Claim Reference** > search `Dataverse` > **Add a new row**. Sign in / confirm the connection if prompted.
2. **Table name:** `ABSLI Claim XXs`.
3. Map the columns (use **Insert dynamic content** – the lightning icon):

| Column | Value |
|---|---|
| Claim Reference | Outputs of **Claim Reference** |
| Policy Number | Policy Number (trigger) |
| Claimant Name | Claimant Name |
| Relationship | Relationship |
| Claim Type | Claim Type |
| Date of Event | Date of Event |
| Claim Status | `Registered` (static text) |
| Contact Email | Contact Email |
| Supervisor Review | Leave blank – you set it in Exercise 4 |

4. **Save**.

## Exercise 4 – Human oversight rule (15 min)
ABSLI SOP: *Death claims must be reviewed by a Claims Supervisor.*
1. Select **+** after **Add a new row** > **Condition**.
2. Condition: **Claim Type** (dynamic) **is equal to** `Death`.
3. In the **True** branch, add **Office 365 Outlook** > **Send an email (V2)**:
   - **To:** your own lab email (acting as the Claims Supervisor)
   - **Subject:** `SUPERVISOR REVIEW: Death claim ` + **Claim Reference** output
   - **Body:** `Policy: [Policy Number]` / `Claimant: [Claimant Name] ([Relationship])` / `Date of event: [Date of Event]` / `Please review within 1 working day.`
4. In **both** branches add **Compose** actions named `Review Yes` (value `Yes`) and `Review No` (value `No`) – or, if your designer supports variables, set a variable `SupervisorReview`.
5. (Optional) After the condition, add **Dataverse** > **Update a row** to set **Supervisor Review** on the new row.
6. Add **Send an email (V2)** after the condition (outside both branches) to the **Contact Email** input:
   - **Subject:** `ABSLI claim intimation received – ` + Claim Reference
   - **Body:** `We have registered your claim intimation. Reference: [Claim Reference]. Our Claims team will contact you with the document checklist. This is a training message.`
7. **Save**.

## Exercise 5 – Respond to the agent and publish (5 min)
1. Select **Respond to the agent** > **+ Add an output** three times:
   - `Claim Reference` = Outputs of **Claim Reference**
   - `Supervisor Review` = in the expression editor type `if(equals(` then insert the **Claim Type** dynamic content, then type `, 'Death'), 'Yes', 'No')`
   - `Status` = `Registered`
2. Open **…** > **Settings** on **Respond to the agent**. Under **Networking**, confirm **Asynchronous response** is **Off** (the agent waits for the reference). Discuss: when would you turn it **On**? (Long-running steps such as multi-day approvals – the agent then can't show the result in the same turn.)
3. Select **Publish**. Go back to **Workflows** and confirm the status is **Published**.

## Exercise 6 – Build the ABSLI Claims Agent (10 min)
1. **Agents** > **New agent**. Name `ABSLI Claims Agent XX`. Confirm solution `ABSLI Customer Care XX` in **Settings**.
2. **Instructions:**
```text
You are the ABSLI Claims Agent. You help nominees and policyholders report (intimate) a claim and understand next steps.
- Be empathetic. For death claims, begin with condolences.
- Use the ABSLI Claims SOP knowledge for claim types, documents and TAT, and cite it.
- Collect: policy number, claimant name, relationship, claim type, date of event, contact email. Ask only for what is missing.
- Summarise the details and ask the user to confirm before using the Register Claim Intimation XX tool.
- After the tool runs, share the claim reference, whether supervisor review is needed, and the document checklist.
- Never predict whether a claim will be approved, paid or rejected. Never guess an email address or policy number.
- If the user cancels, acknowledge and do not register anything.
```
3. **Knowledge:** upload `ABSLI-Claims-SOP.md`. Name `ABSLI Claims SOP`, description `Claim types, who can intimate, required documents, TAT, supervisor review rule and status values.`
4. **Skills:** upload `claim-intake-triage/SKILL.md`.
5. **Tools** > **Add a tool** > **Workflows** filter > select `Register Claim Intimation XX`.
   - **Description for AI:** `Registers a claim intimation in the ABSLI claims table, notifies a supervisor for death claims and emails the claimant. Use only after all six details are collected and the user has confirmed them.`
   - Confirm all six inputs are **Fill with AI** with the descriptions from the contract.
   - Turn on **end-user confirmation** for this tool.
6. **Save**.

## Exercise 7 – Test all four paths (10 min)
New Preview conversation for each:

| Path | Send | Expected |
|---|---|---|
| Success | `My husband Vikram Rao passed away on 12 Nov 2026. Policy ABS1000107. I'm Lakshmi Rao, his wife. My email is <your lab email>.` | Condolences → summary → confirmation → reference returned → **Supervisor Review: Yes** → two emails in your inbox → new row in `ABSLI Claim XX` |
| Missing info | `I want to report a hospital cash claim.` | Asks for the missing details, does not guess |
| Cancellation | Start a valid claim, then at the confirmation reply `Cancel, don't register it.` | Acknowledges; **no** workflow run in the workflow's **Activity** tab |
| Failure | Open the workflow > **Run** (▶) with Contact Email = `not-an-email` | Run fails at **Send an email**; open **Activity** > filter **Failed** > read the error on the failed step |

**Error-handling discussion:** the failed run still created the Dataverse row before the email step failed. How would you make the process safe? (Validate inputs first; put the email before the write or add a compensating step; return a clear error output to the agent.)

## Completion criteria
- [ ] Workflow published with a 6-input / 3-output contract.
- [ ] Claim written to Dataverse; supervisor email only for death claims.
- [ ] Claims Agent uses the workflow only after confirmation.
- [ ] Four test paths executed; failed run diagnosed in Activity.

**Next:** Lab 05 – combine the agents into a multi-agent hub.
