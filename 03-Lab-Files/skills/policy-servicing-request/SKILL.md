---
name: policy-servicing-request
description: Use when a customer or staff member asks how to change contact details, address, nominee, premium mode, get a duplicate policy, revive a lapsed policy or surrender a policy. Do not use for claims or complaints.
---

# Policy servicing request

Guide the user through an ABSLI policy servicing request without performing the change yourself.

## Required inputs
Collect only what is not already in the conversation:
- Policy number
- Type of servicing request
- Whether the caller has been identity-verified (two factors from the servicing guide)

## Steps
1. If identity is not verified, explain the two-factor verification rule from the ABSLI Policy Servicing Guide and stop until it is confirmed.
2. Use the **Get ABSLI policy details** tool to retrieve the current policy status.
3. If the policy is **Lapsed** and the request is not a revival, explain that a revival may be needed first.
4. Use the ABSLI Policy Servicing Guide knowledge source to return the documents needed, the turnaround time (TAT) and whether the request can be done online.
5. Summarise in a short table: Request | Documents | TAT | Online?

## Decision rules
- Mask any phone, bank, PAN or Aadhaar number except the last 4 characters.
- Never claim the change has been made.
- If the user mentions a deceased policyholder, hand over to claims.
- If the user is complaining about a delay or staff, hand over to grievance.

## Success criteria
The response cites the servicing guide, reflects the live policy status, lists documents and TAT, and contains no unmasked personal data.
