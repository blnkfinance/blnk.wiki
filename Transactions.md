Transactions record all ledger events. Transaction are recorded as either  ```Debit(DR)``` ```Credit(CR)```.


### Debit/Credit

```Debits``` and ```Credits``` are used to record all of the events that happen to a ledger, and to ensure that the ledger remains in balance. By using debits and credits, it is possible to track the movement of money between balances and to maintain an accurate record of financial transactions.

### Transaction Properties

| Property | Description                                                                          | Type |
| ------ |--------------------------------------------------------------------------------------| --- |
| id | Transaction ID                                                                       | string |
| amount | Transaction Amount                                                                   | int64 |
| DRCR | Credit or Debit indicator                                                            | string |
| currency | Transaction currency                                                                 | string
| ledger_id | The Ledger the transaction belongs to                                                | string |
| balance_id | The balance the belongs to                                                           | string |
| status | The status of the transaction. example: ```APPLIED```, ```QUEUED```, ```SCHEDULED``` | string |
| reference | Unique Transaction referecence                                                       | string |
| description | Transaction description                                                              | string |
| meta_data | Custom metadata                                                                      | object |

### Immutability
Transactions are immutable, this means that the records of the transaction cannot be altered or tampered with once they have been recorded. This is an important feature of transactions, as it ensures that the record of a transaction remains accurate and unchanged, even if the transaction itself is modified or reversed at a later time.

### Idempotency
Transactions are idempotent, "idempotent" means that the effect of a particular operation will be the same, no matter how many times it is performed. In other words, if a transaction is idempotent, then repeating the transaction multiple times will have the same result as performing it just once.

Idempotence is an important property of transactions, as it ensures that the outcome of the transaction is predictable and consistent, regardless of how many times it is performed. This can be particularly useful in situations where a transaction may be repeated due to network errors or other issues that may cause the transaction to fail.

**For example, consider a transaction that involves transferring money from one bank account to another. If the transaction is idempotent, then it will not matter how many times the transaction is repeated – the end result will always be the same. This helps to prevent unintended consequences, such as multiple transfers occurring or funds being mistakenly credited or debited multiple times.**

Blnk ensures Idempotency by leveraging ```reference```. Every transaction is expected to have a unique reference. Blnk ensures no two transactions are stored with the same reference. This helps to ensure that the outcome of the transaction is consistent, regardless of how many times the transaction is performed.


### Queuing Translations

Queuing plays a vital role in managing and optimizing transactions within Blnk. It enhances performance and ensures synchronization, allowing only one transaction to act on a balance at any given time. This section provides key insights into how Blnk leverages queues for efficient transaction processing.

#### Key Notes

1. **Partitioning for Similar Transactions**: Blnk employs a partitioning strategy where similar transactions belonging to the same balance are grouped together. This ensures that related transactions are processed sequentially, maintaining data consistency and reducing the likelihood of conflicts.

2. **Idempotency and Queue Transactions**: The idempotent nature of transactions, as discussed earlier, complements queue support seamlessly. By combining idempotency with queues, Blnk guarantees that even if a transaction is repeated, the outcome remains consistent. This is crucial in scenarios where network errors or other issues may cause a transaction to be reattempted.

#### Architecture Overview

To provide a visual representation of how queue support fits into the Blnk architecture, refer to the diagram below:

![Blnk Architecture](https://res.cloudinary.com/dp8bwjdvg/image/upload/v1697446181/lopw0lqnqwsyo5nul79z.png)


### Scheduling Transactions for Future Processing
Blnk offers a powerful feature that allows you to schedule transactions for future execution with ease. By including the "scheduled_for" parameter in your transaction payload, you can precisely specify when you want a transaction to take place. Here's a breakdown of how it works:

```json
{
    "amount": 10000,
    "tag": "Commission Earned",
    "reference": "ref",
    "drcr": "Credit",
    "currency": "NGN",
    "ledger_id": "ldg_3fa24854-211f-4248-9611-a7744aeaefcd",
    "balance_id": "bln_0abdbf91-d4b7-4917-bfdc-7fdf1680a3ca",
    "scheduled_for": "2023-10-08T19:48:00Z"
}
```