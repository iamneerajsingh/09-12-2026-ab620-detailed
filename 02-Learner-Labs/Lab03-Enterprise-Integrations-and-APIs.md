# Lab 03 – Enterprise Integrations and APIs

| | |
|---|---|
| **Duration** | 80 minutes |
| **Topics covered** | Dataverse, standard / premium / custom connectors, REST APIs, OpenAPI, authentication, error handling, asynchronous processing, secure connectivity, integration monitoring, MCP |
| **Output** | Policy Servicing Agent reads live policy data from Dataverse and calls the ABSLI Policy Status API through a custom connector |

## Before you start
- Lab 02 completed.
- Files: `03-Lab-Files/data/ABSLI_Policies.csv`, `03-Lab-Files/data/ABSLI_Claims.csv`, `03-Lab-Files/api/absli-policy-api.swagger.json` (trainer gives you the updated version with the real host name) and the **API subscription key** (trainer shares in class chat).

### Integration patterns you will use
| Pattern | ABSLI example | Connector type | Auth |
|---|---|---|---|
| System of record in Dataverse | Policy and claim tables | Microsoft Dataverse (standard in Copilot Studio) | Entra ID, end-user or maker credentials |
| Internal REST API behind API Management | Policy Status API | **Custom connector** from OpenAPI | API key (lab) → OAuth 2.0 / Entra ID (production) |
| Asynchronous back-office request | Create service request returns **202 Accepted** | Custom connector | Same |
| On-premises system | Core policy admin system | Custom connector + **on-premises data gateway** or API Management | OAuth / gateway |

---

## Exercise 1 – Create Dataverse tables from CSV (20 min)
1. Go to `https://make.powerapps.com`, confirm **ABSLI-DEV**.
2. Select **Solutions** > open `ABSLI Customer Care XX`.
3. Select **+ New** > **Table** > **Table from CSV / Excel** (label may read *Import an Excel or .CSV file*).
4. Upload `ABSLI_Policies.csv`. Wait for the preview.
5. Select **Table properties** and set:
   - **Display name:** `ABSLI Policy XX`
   - **Primary column:** `Policy Number`
6. Review column data types in the preview and fix them if needed:

| Column | Data type |
|---|---|
| Premium Amount, Sum Assured | Currency (or Decimal) |
| Next Due Date, Policy Start Date | Date only |
| Policy Status, Premium Frequency | Text (Choice is better in production – discuss) |
| Mobile Last4 | Text (never store full numbers you don't need) |

7. Select **Save and exit** / **Create**. Wait for the import to finish and open the table – you should see **8 rows**.
8. Repeat steps 3–7 for `ABSLI_Claims.csv` → display name `ABSLI Claim XX`, primary column `Claim Reference` (3 rows). You use this table in Lab 04.
9. Note the **logical name** of the Policy Number column: open the table > **Columns** > `Policy Number` > **Advanced options** > **Logical name** (for example `absxx_policynumber`). Write it down.

✅ **Checkpoint:** both tables exist inside your solution and show data.
<img width="2413" height="1018" alt="image" src="https://github.com/user-attachments/assets/1eb8a708-7c2a-433e-91ac-e136075d1e20" />


## Exercise 2 – Add a Dataverse connector tool (20 min)
1. In Copilot Studio open `ABSLI Policy Servicing Agent XX` > **Build** tab > **Tools** > **Add a tool**.
2. Select **Connectors**, search `Dataverse`, expand **Microsoft Dataverse** and select **List rows from selected environment** (or **List rows**). Select **+ Add** and create / confirm the connection with your lab account.
3. Select the new tool under **Tools** and configure:
   - **Name:** `Get ABSLI policy details`
   - **Description for AI:** `Looks up one ABSLI policy by its policy number and returns live status, plan, premium amount and frequency, next due date, sum assured and branch. Use whenever a user mentions a policy number.`
4. Configure the **inputs**:

| Input | How to fill | Value / description |
|---|---|---|
| Environment | Custom value | ABSLI-DEV (current) |
| Table name | Custom value | `ABSLI Policy XX` (plural name, e.g. *ABSLI Policy XXs*) |
| Filter rows | Fill with AI | Description: `OData filter on the policy number, exactly in the form absxx_policynumber eq 'ABS1000102'. Use the policy number the user gave; never guess it.` (use your own logical name) |
| Select columns | Custom value | Only the columns the agent needs, e.g. `absxx_policynumber,absxx_policystatus,absxx_planname,absxx_premiumamount,absxx_premiumfrequency,absxx_nextduedate,absxx_sumassured,absxx_branch` |
| Row count | Custom value | `1` |

   > **Data minimisation:** we deliberately do **not** return email or mobile columns. The agent can't leak what it never receives.
5. **Authentication / credentials:** keep **End user credentials** (the user's own Dataverse permissions apply – least privilege). Discuss with your trainer when maker-provided credentials are acceptable.
6. Select **Save**.
7. Test in a new Preview conversation:

| Send | Expected |
|---|---|
| `What is the status of policy ABS1000102?` | Grace Period, INR 5,200 due 28-Nov-2026, cover continues (status meaning from the guide) |
| `A verified customer on ABS1000103 wants to change premium mode to monthly.` | Skill + tool: policy is Lapsed → revival first; mode change only on anniversary |
| `Status of ABS9999999?` | **Error handling:** agent says no policy was found; does not invent data |

8. If the tool is not called, open the activity view and check: did the agent understand a policy number was present? Improve the tool **description**, not the instructions.

## Exercise 3 – Build a custom connector for the ABSLI Policy Status API (25 min)
> **No Azure mock in your class?** Your trainer will demo this exercise. Read along and go to Exercise 4.

### 3.1 Create the connector
1. In Power Apps, open your solution > **+ New** > **Automation** > **Custom connector**.
2. On the connector page select the drop-down next to **Create** (or **Import**) > **Import an OpenAPI file**.
3. **Connector name:** `ABSLI Policy API XX`. Select `absli-policy-api.swagger.json` > **Continue**.
4. **General** tab: confirm **Host** = the APIM host your trainer gave you and **Base URL** = `/absli-policy`.
5. **Security** tab: **Authentication type** = **API Key**. Parameter label `Subscription key`, Parameter name `Ocp-Apim-Subscription-Key`, Location **Header**.
6. **Definition** tab: you should see two actions, `GetPolicyStatus` and `CreateServiceRequest`. Select each and confirm the **Summary** and **Description** are filled (the agent uses them).
7. Select **Create connector**.

### 3.2 Test the connector
1. Open the **Test** tab > **+ New connection** > paste the subscription key > **Create connection**. Return to the connector (refresh if needed).
2. Select `GetPolicyStatus`, enter `ABS1000102`, select **Test operation**. Expect **200** and a JSON body with `status: "Grace Period"`.
3. Select `CreateServiceRequest`, use body `{"policyNumber":"ABS1000101","requestType":"ContactChange","notes":"lab test"}`. Expect **202 Accepted** with a `serviceRequestNumber`.

### 3.3 Add the API as agent tools
1. Back in Copilot Studio: agent > **Tools** > **Add a tool** > filter **Custom connector** (or search `ABSLI Policy API XX`).
2. Add **GetPolicyStatus**. Name `Get policy premium due status`. Description: `Returns the premium amount due, due date, grace end date and auto-debit status for a policy number from the core policy system.`
3. Add **CreateServiceRequest**. Name `Log servicing request`. Description: `Logs a servicing request in the back office and returns a service request number. Processing is asynchronous; the request is NOT completed when this returns.` In the tool settings, turn on **end-user confirmation** (ask the user before running).
4. Add this line to the agent **Instructions** under *How to work*: `When Log servicing request returns, tell the user the service request number and the expected TAT. Never say the change is complete.` Save.
5. Test: `Please log a contact change request for verified customer on ABS1000101.` Confirm when prompted. Expect a service request number and TAT – and wording that it is *logged*, not *done*.

> **Asynchronous processing discussion:** a 202 response means "accepted, will be processed later". Production designs add a status endpoint, a callback or a workflow that notifies the customer when the back office finishes.

## Exercise 4 – (Optional) Connect an MCP server (5 min)
If your trainer has enabled it, add the **Dataverse MCP server** (Tools > **Model Context Protocol**) to explore how MCP exposes many operations through one tool. Compare it with the single-purpose connector tool: which one gives you more control over what the agent can do? (Answer: the single-purpose tool with fixed inputs.)

## Exercise 5 – Integration architecture review (10 min, pairs)
Open `04-Templates/Integration-Design-Template.md` and complete it for the **Policy Status API** going to production:
- **Authentication:** move from API key to OAuth 2.0 with an Entra ID app registration; APIM validates the token.
- **Secure connectivity:** APIM in front of internal services; private endpoints / VNet integration for Power Platform; on-premises data gateway for legacy systems.
- **Error handling:** 404 / 429 / 5xx – what does the agent say? What does the workflow retry?
- **Monitoring:** APIM analytics + Application Insights; Copilot Studio activity; alert owner.
- **Data classification:** what fields leave the core system and why?

## Completion criteria
- [ ] `ABSLI Policy XX` and `ABSLI Claim XX` tables in your solution with data.
- [ ] Dataverse tool returns live status; not-found case handled without invention.
- [ ] Custom connector created, tested (200 and 202) and added as two tools (or demo observed).
- [ ] Service request tool asks for confirmation and describes asynchronous processing correctly.
- [ ] Integration design template completed.

**Next:** Lab 04 – deterministic workflows for claims intimation.
