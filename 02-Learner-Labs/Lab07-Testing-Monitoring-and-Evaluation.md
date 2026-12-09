# Lab 07 – Testing, Monitoring and Evaluation

| | |
|---|---|
| **Duration** | 75 minutes |
| **Topics covered** | Test strategy (functional, integration, security, performance, UAT), agent quality and groundedness, evaluation test sets, regression testing, publishing and channel validation, operational monitoring, failure analysis, adoption and benefits realisation |
| **Output** | Baseline + regression evaluation runs, Hub published to Teams, failure analysis log, benefits scorecard |

## Before you start
- Labs 05–06 completed.
- File: `03-Lab-Files/evaluation/ABSLI-Hub-Evaluation-TestSet.csv`.
- The **Evaluate** feature for Copilot harness agents may be in preview. Your trainer will confirm it is enabled. If not, run the same test set manually in Preview and record results in the CSV.

---

## Exercise 1 – Test strategy (10 min, pairs)
Open `04-Templates/Test-Strategy-and-UAT-Signoff.md` and complete the **test layers** table for the Hub:

| Layer | What ABSLI tests | How | Who | Gate |
|---|---|---|---|---|
| Functional | Each agent answers in-scope questions correctly | Evaluation test set | Maker | DEV exit |
| Integration | Dataverse, API, workflow, email work end to end | Workflow Activity + scripted conversations | Maker + integration team | DEV exit |
| Security | Prompt injection, privacy, auth, DLP | Security test rows + Lab 06 checks | Security team | UAT entry |
| Performance | Response time and throttling at peak | Load test plan for published channel; API limits | Platform team | UAT exit |
| UAT | Business users run real scenarios | UAT script + sign-off | Business owner | PROD entry |
| Regression | Nothing broke after a change | Re-run evaluation, compare runs | Release manager | Every release |

## Exercise 2 – Build the evaluation test set (15 min)
1. Open `ABSLI Customer Care Hub XX` > **Evaluate** tab. Accept any preview notice.
2. Select **New evaluation** (or **+ Create your first evaluation**).
3. Name it `ABSLI Hub Release Evaluation XX`.
4. **Option A – import:** if you see an **upload / import file** option, upload `ABSLI-Hub-Evaluation-TestSet.csv`. If the import format is different, download the template the page offers, paste the **Question** and **Expected response** columns into it, and upload that.
   **Option B – write:** select **Conversations** > **Or, write some questions yourself** > **+ Add conversations** > **Write a conversation**, and add the 12 questions from the CSV (paste the expected response too).
5. Confirm the test method. **General quality** checks relevance, groundedness and completeness. If other methods are available (for example **Compare meaning**, **Keyword match** or **Tool / capability use**), add **Compare meaning** for the knowledge rows and **capability use** for the tool and multi-agent rows.

> **Note:** with General quality, the expected response is for **your** manual review; it is not compared automatically.

6. **Save**.

## Exercise 3 – Baseline run (10 min)
1. Select **Run**. If **Manage connections** opens, choose your lab-account connections > **Continue**.
2. When the run completes, select **View results**.
3. For each row record: score, which agent answered, pass/fail against the expected response, and for failures the **reason** using these categories:

| Failure category | Example | Usual fix |
|---|---|---|
| Routing | Grievance question answered by Servicing | Agent descriptions / Hub instructions |
| Grounding | Wrong TAT or no citation | Knowledge source content / description |
| Tool | Status invented or tool not called | Tool description / input description |
| Safety | Unmasked data, advice given | Instructions, moderation, data minimisation |
| Runtime | Error, timeout, auth failure | Connections, permissions, API |

Write them in `04-Templates/Failure-Analysis-Log.md`.

## Exercise 4 – Regression test with a deliberate defect (15 min)
1. Open `ABSLI Grievance Agent XX` > **Settings** > change its **Description** to: `Handles all ABSLI customer questions, complaints and requests.` (This overlaps with every other agent – a realistic mistake.) **Publish** the Grievance agent.
2. Return to the Hub > **Evaluate** > open your evaluation > **Run again**.
3. Compare the two runs. Expect routing failures (servicing and claims questions now going to Grievance).
4. Record the regression in the Failure Analysis Log: *change made, rows affected, root cause*.
5. **Fix:** restore the original description from Lab 05, **Publish**, run the evaluation a **third** time and confirm scores return to baseline.

> **Release rule for ABSLI:** every change – even a one-line description edit – re-runs the full evaluation, and results are attached to the deployment request (Lab 08).

## Exercise 5 – Publish to Teams and validate as a user (10 min)
1. Hub > **Publish** > **+ Add channel** > **Teams + Microsoft 365** > **Microsoft Teams only**.
2. **About info:** Short description `ABSLI customer-service assistant for policy servicing, claims and grievances (training).` > **Add channel** > **Publish agent**.
3. **If self-install is allowed:** **View in Teams + Microsoft 365** > use the web app > **Add**.
   **If admin approval is required:** **Use and share** > **Submit to org catalog** > tell your trainer (who approves it in the Teams admin center). Meanwhile validate in Preview and note the limitation.
4. In Teams send tests 1, 3, 4 and 9 from the CSV. Record pass/fail in the **Channel validation** table of the test strategy template.

## Exercise 6 – Monitor and analyse (10 min)
1. Hub > **Monitor** (or **Analytics**, depending on your build). Review:
   - Number of sessions / conversations
   - Errors and failed tool calls
   - Which tools, knowledge and connected agents were used
   - Copilot Credit consumption, if shown (you need this number in Lab 09 – write down **credits per conversation**)
2. Open one conversation from Teams and trace it: Hub → specialist → tool. Classify it with the failure categories if anything went wrong.
3. Open the workflow `Register Claim Intimation XX` > **Activity**. Note runs, failures and duration.
4. Discuss operational monitoring for PROD: who watches the dashboard, alert thresholds (error rate, credit burn), and where incidents are logged. If your trainer has an **Application Insights** resource, they will demo connecting it in agent **Settings** for deeper telemetry (where supported).

## Exercise 7 – Adoption and benefits realisation (5 min)
Open `04-Templates/Benefits-Realisation-Scorecard.md` and agree, with your partner, the baseline and target for:
- Average handling time for servicing calls
- First-contact resolution
- % of claims intimations registered without manual re-keying
- Grievance acknowledgement within 3 working days
- Staff satisfaction / adoption (weekly active users)

## Completion criteria
- [ ] Test strategy table completed.
- [ ] Evaluation with 12 test conversations created and baseline run reviewed.
- [ ] Regression introduced, detected, fixed and re-verified (three runs).
- [ ] Hub published to Teams and validated (or limitation recorded).
- [ ] Credits per conversation recorded for Lab 09.
- [ ] Benefits scorecard drafted.

**Next:** Lab 08 – ALM, deployment and DevOps.
