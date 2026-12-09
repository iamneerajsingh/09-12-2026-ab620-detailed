# Trainer setup: ABSLI Policy Status API mock (Azure API Management)

Time: about 25 minutes, once per class. Needs an Azure subscription where you can create API Management.

1. Azure portal > **Create a resource** > **API Management**. Tier: **Consumption** (fastest to create). Name e.g. `absli-training-<yourinitials>`. Region: Central India.
2. When deployed, open the instance > **APIs** > **+ Add API** > **OpenAPI** > upload `absli-policy-api.swagger.json`. API URL suffix: `absli-policy`.
3. Select **All operations** > **Inbound processing** > **+ Add policy** > **Mock responses**. Choose `200 OK` for GetPolicyStatus and `202 Accepted` for CreateServiceRequest. Save. (Mock responses use the examples in the file.)
4. **Subscriptions** > create a subscription `absli-class` scoped to this API. Copy the primary key.
5. Test: **Test** tab > GetPolicyStatus > policyNumber `ABS1000102` > **Send**. Expect HTTP 200 with the example body.
6. Edit `absli-policy-api.swagger.json` and replace `REPLACE-WITH-APIM-NAME` with your instance name. Share the updated file and the subscription key with learners (classroom chat only; rotate the key after class).

Note: the mock always returns the same example body. That is intentional; Lab 03 compares it with Dataverse data to discuss "system of record" design.

**No Azure?** Skip the custom connector exercise. Learners still complete the Dataverse tool exercise, and you demo the custom connector from the slides.
