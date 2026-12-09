# Integration Design – ABSLI Policy Status API (Lab 03)

| Area | Lab design | Production design | Owner |
|---|---|---|---|
| System of record | APIM mock + Dataverse copy | | |
| Connector type | Custom connector (OpenAPI) | | |
| Authentication | API key in header | OAuth 2.0 / Entra ID app registration; APIM validate-jwt | |
| Credentials model | Shared connection | End-user vs service account – decision: | |
| Network path | Public APIM endpoint | APIM internal + private endpoints / VNet support / on-prem gateway | |
| Data returned | Status, premium, due date | Minimum fields only: | |
| Error handling (404/429/5xx) | Agent says not found | Retry policy, user message, fallback | |
| Asynchronous operations | 202 + SR number | Status endpoint / callback / notification workflow | |
| Throttling / limits | n/a | APIM rate limits; connector limits | |
| Monitoring | APIM test console | APIM analytics + Application Insights + alerts | |
| Data classification | Fictional | | |
| DLP classification | Business | | |
