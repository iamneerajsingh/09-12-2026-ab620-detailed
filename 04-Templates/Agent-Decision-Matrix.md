# ABSLI Agent Decision Matrix (Lab 00)

Decision questions for each use case:
1. **Who** are the users (staff with M365 Copilot, staff without, customers)?
2. Must the output be **deterministic** / auditable every time?
3. Does it need **live systems** (Dataverse, core policy system, APIs)?
4. Does it **act** (create, update, send) or only inform?
5. Is it **customer-facing**?
6. Is **pro-code control** needed (custom models, custom RAG, specialised orchestration)?

| # | ABSLI use case | Q1 Users | Q2 Det.? | Q3 Live? | Q4 Acts? | Q5 Cust.? | Q6 Pro-code? | Technology choice | Reason (one line) |
|---|---|---|---|---|---|---|---|---|---|
| 1 | HR / policy FAQ for employees (leave, travel) | | | | | | | | |
| 2 | Servicing staff assistant – rules, TAT, documents, live policy status | | | | | | | | |
| 3 | Claims intimation registration with supervisor review | | | | | | | | |
| 4 | Nightly premium-due reminder emails to customers | | | | | | | | |
| 5 | Customer-facing chatbot on the ABSLI website / WhatsApp | | | | | | | | |
| 6 | Underwriting document extraction and risk summarisation across millions of documents | | | | | | | | |
| 7 | Sales manager meeting prep from their own emails and files | | | | | | | | |
| 8 | Grievance triage that classifies each complaint and routes to a queue | | | | | | | | |
