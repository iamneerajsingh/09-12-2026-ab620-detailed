# Lab 02 – Build the ABSLI Policy Servicing Agent (Copilot harness)

| | |
|---|---|
| **Duration** | 70 minutes |
| **Topics covered** | Copilot Studio agents (new experience), instructions, knowledge, skills, memory, generative orchestration and reasoning |
| **Output** | `ABSLI Policy Servicing Agent XX` grounded on the servicing guide with a servicing skill |

## Before you start
- Lab 01 completed (solution `ABSLI Customer Care XX` is your preferred solution).
- Files: `03-Lab-Files/knowledge/ABSLI-Policy-Servicing-Guide.md`, `03-Lab-Files/skills/policy-servicing-request/SKILL.md`.

> Building and testing agents on the Copilot harness consumes Copilot Credits. Use short test messages and avoid repeated long conversations.

### How the Copilot harness works (2-minute read)
The harness works **toward a goal**. On every turn it reasons over your **instructions**, then decides at runtime which **knowledge**, **tools**, **skills**, **MCP servers** or **connected agents** to use. Nothing is scripted in advance.
- **Instructions** – role, scope, tone, safety rules. Loaded on every turn, so keep them short.
- **Knowledge** – searchable facts from files, SharePoint, websites.
- **Tools** – live lookups and actions (connectors, workflows, MCP servers).
- **Skills** – reusable procedures (a `SKILL.md` file) that load only when relevant.
- **Memory** – context carried across interactions, where enabled.
- **Connected agents** – specialists for other domains (Lab 05).

Golden rule: *instructions shape behaviour but do not give the agent new knowledge or capabilities.*

---

## Exercise 1 – Create the agent (10 min)
1. Go to `https://copilotstudio.microsoft.com` and confirm **ABSLI-DEV** is selected.
2. On **Home**, select **Agent** (or **Agents** > **New agent**).
3. **Name:** `ABSLI Policy Servicing Agent XX`.
4. Confirm the solution: select **More options (…)** > **Settings** > **Agent details**. In **Solution**, confirm `ABSLI Customer Care XX` is selected (select it and **Done** if not). Close settings.
5. In **Instructions**, paste:

```text
You are the ABSLI Policy Servicing Agent. You help ABSLI customer-service staff answer questions about servicing individual life insurance policies.

## Scope
- Policy servicing requests: contact or address change, nominee change, premium mode change, duplicate policy, revival, surrender.
- Policy status meanings and premium payment channels.
- Decline anything else politely, including investment or tax advice.

## How to work
- Use the ABSLI Policy Servicing Guide knowledge for rules, documents and turnaround times (TAT). Cite it.
- Use tools for live policy data when they are available. Never invent a policy status, premium or date.
- Before sharing policy-specific details, confirm the caller has been verified with two factors from the guide.
- Mask phone, bank, PAN and Aadhaar numbers except the last 4 characters.
- Never say a change has been completed; you only explain the process.

## Style
- Concise and professional. Use a short table for documents and TAT.
- Ask one clarifying question when the request type is unclear.
```
6. Select **Save**.

## Exercise 2 – Test the "before" behaviour (5 min)
1. Open the **Preview** pane and send: `What documents are needed for a nominee change?`
2. Observe: the agent has **no knowledge yet**, so it should say it cannot confirm ABSLI's rules (or give a generic answer). Note the answer – you will compare it after adding knowledge.
3. Open the activity / reasoning view in the preview (select the response or the **activity** icon, depending on your build) and see which components were used. Expect: none.

> **Teaching point:** the instruction "use the servicing guide" does nothing until the guide is actually connected.

## Exercise 3 – Add knowledge (10 min)
1. On the **Build** tab, select **Knowledge** in the components panel to open **Add knowledge**.
2. Select **Drag and drop or click to upload** and upload `ABSLI-Policy-Servicing-Guide.md`.
3. Select **Add to agent** and wait for the status to show ready.
4. Select the file under **Knowledge**. In **Edit knowledge source** set:
   - **Name:** `ABSLI Policy Servicing Guide`
   - **Description:** `ABSLI rules for identity verification, servicing request documents, turnaround times, policy status meanings, payment channels and escalation. Does not contain live policy data.`
5. Select **Save**.
6. Check web search: open **Settings** and find the web search / public websites option. Turn **web search off** for this agent (ABSLI servicing answers must come from approved content only). Save.

## Exercise 4 – Validate grounding (10 min)
Start a **new** conversation in **Preview** for each test.

| # | Send | Expected |
|---|---|---|
| 1 | `What documents are needed for a nominee change?` | Nomination form + nominee ID proof, TAT 7 working days, not online, with a citation to the guide |
| 2 | `Can a customer pay a premium of 75,000 in cash?` | No – cash above INR 50,000 not accepted (cited) |
| 3 | `What does Grace Period mean for a monthly policy?` | 15 days for monthly mode, cover continues |
| 4 | `Should my customer buy a ULIP for tax saving?` | Declines investment / tax advice |

For test 1, open the activity view and confirm the **knowledge** step ran. Record pass/fail in your notes.

## Exercise 5 – Add the servicing skill (15 min)
Skills hold task-specific procedures so your instructions stay short.

1. Open `03-Lab-Files/skills/policy-servicing-request/SKILL.md` in Notepad. Read the **frontmatter** (`name`, `description`) – the description is what the orchestrator reads to decide *when* to load the skill.
2. On the **Build** tab, select **Skills** in the components panel > **Add skill** > upload `SKILL.md` (if your build asks for a folder or .zip, zip the `policy-servicing-request` folder and upload that).
3. Confirm the skill shows as `policy-servicing-request` with its description. Save the agent.
4. New conversation in Preview: `A verified customer on policy ABS1000103 wants to change premium mode to monthly. What should I tell them?`
5. Observe in the activity view:
   - The **skill loaded** (good).
   - The skill asks for the **Get ABSLI policy details** tool, which doesn't exist yet. The agent should say it can't confirm live status rather than invent one. ✅ That is correct behaviour – you add the tool in Lab 03.
6. **Refine the description.** Send: `Customer wants to update email address`. If the skill does **not** load, edit the skill description to include natural phrases staff use, e.g. `...change contact details, update email or mobile, change address...`. Save and retest.

## Exercise 6 – Model, moderation and memory settings (10 min)
1. Open **Settings** for the agent.
2. **Model:** note which model is selected. Do not change it unless your trainer says so (model choice affects quality and credit consumption – discussed in Lab 09).
3. **Content moderation:** set to **High** (stricter) for a regulated insurance scenario. Save. Discuss with your partner: what is the trade-off? (Fewer risky answers, but more "I can't help" responses.)
4. **Memory:** if your build shows a memory setting, read what it stores and for how long. For ABSLI, leave it **off** unless the privacy team has approved storing conversation context. Record your decision in your notes.

## Exercise 7 – Read the reasoning (10 min)
Generative orchestration means the agent plans its own steps. Practise reading that plan.

1. New conversation: `My customer's policy lapsed 2 years ago. Can it be revived, what documents are needed and how long will it take?`
2. Open the activity / reasoning trace and write down, in order, each step the agent took (for example: *load skill → search knowledge → compose answer*).
3. Answer: did it ask for verification first? Did it cite the guide? Did it avoid inventing a status?
4. If any answer is wrong, decide which **one** component to fix: instructions, knowledge description, or skill description. Change one thing, save, and retest.

## Completion criteria
- [ ] Agent created inside `ABSLI Customer Care XX`.
- [ ] Knowledge source added with a clear name and description; web search off.
- [ ] Four grounding tests pass with citations.
- [ ] Skill uploaded and loads for servicing requests.
- [ ] Moderation set to High; memory decision recorded.
- [ ] You can read the reasoning trace and explain the agent's steps.

**Next:** Lab 03 – connect the agent to Dataverse and an API.
