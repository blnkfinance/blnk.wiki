The fintech domain is vast, with diverse systems speaking different "data languages." Integrating them can be a challenge. Blnk tackles this with **Events** and **Mappers**, making integrations smoother and more consistent.
### Events

**Events** in Blnk are external financial activities that need to be documented or processed. Think of them as real-time notifications about transactions, verifications, or any other significant activity.These could be anything from a successful card transaction to a transfer verification.

### Mappers

While events notify Blnk about an activity, **Mappers** ensure Blnk understands this information. They act as "translators," converting data from various external systems into a standardized format that Blnk can process.

### Quick Example:

Let's say you're Connecting Blnk to different payment processors like Bloc and Stripe. Each sends transaction details differently.

Instead of tweaking Blnk for each system, you use **Mappers**. For a `transaction.new` event from Bloc with fields like `data.amount` and `data.reference`, a mapper translates this into Blnk's language.

### Code Samples:

**Creating a Mapper for Bloc**:
```json
{
    "name": "Bloc transaction webhook mapping",
    "mapping_instruction": {
        "amount": "{data.amount}",
        "reference": "{data.reference}",
        "currency": "{data.currency}"
    }
}
```

**Creating an Event using the created Bloc Mapper**:
```json
{
    "mapper_id": "map_3db6f05a-8f5a-43e4-a91c-b5a6c5e7d5a1",
    "drcr": "Credit",
    "balance_id": "bln_c1750613-b4b0-4cde-9793-459165a8715f",
    "data": {
        "event": "transaction.new",
        "data": {
            "amount": 30000,
            "currency": "NGN",
            "reference": "1jhbs3ozmen0k7y5e333feeme3rrr33ewwedffdew",
            "source": "Collection Account",
            "status": "successful"
        }
    }
}
```

**Generates and records transaction for processing**:
```json
{
  "id": "txn_9da2b9bc-a0f4-4832-bb2a-5a493eedb5b3",
  "tag": "",
  "reference": "1jhbs3ozmen0k7y5e333feeme3rrr33ewwedffdew",
  "amount": 30000,
  "currency": "NGN",
  "drcr": "Credit",
  "status": "QUEUED",
  "ledger_id": "ldg_db5eabf0-4152-47cf-8353-d1729a491962",
  "balance_id": "bln_c1750613-b4b0-4cde-9793-459165a8715f",
  "credit_balance_before": 246000,
  "debit_balance_before": 0,
  "credit_balance_after": 276000,
  "debit_balance_after": 0,
  "balance_before": 246000,
  "balance_after": 276000,
  "created_at": "2023-10-19T07:59:22.052869+01:00",
  "scheduled_for": "0001-01-01T00:00:00Z"
}
```