# Accounts in Blnk

Blnk provides robust account management capabilities, enabling the creation and management of external accounts seamlessly. This feature is essential for fintech products that offer account number issuance to their customers.

## Creating and Managing Accounts

Accounts in Blnk can be easily created and managed. They can be tied to a balance, allowing transactions recorded on an account to reflect on the associated balance. This Connection enhances the transparency and consistency of financial records.

To create an account, the following JSON structure is used:

```json
{
    "bank_name": "Blnk bank",
    "number": "30888888832",
    "identity_id": "idt_0501db5c-baf9-4be1-a931-f4bae7f3a41d",
    "balance_id": "bln_c1750613-b4b0-4cde-9793-459165a8715f"
}
```

In this example:
- `bank_name` specifies the name of the bank.
- `number` is the unique account number.
- `identity_id` links the account to a specific identity in Blnk.
- `balance_id` associates the account with a particular balance.
---

## Account-Balance Linkage
Accounts in Blnk can be directly tied to specific balances. This linkage ensures that transactions recorded on an account are accurately reflected in the associated balance, providing a comprehensive view of financial activities.

### External Account Generation
Blnk supports automated account number generation through external sources. This feature allows Blnk to fetch new account numbers from a specified RESTful service whenever a new account is created.

#### Configuration for External Account Generation
To enable external account number generation, include the following configuration in your Blnk config:

```json
"account_number_generation": {
    "http_service": {
        "url": "https://example.com/generate_account_number",
        "method": "POST",
        "headers": {
            "Content-Type": "application/json",
            "Authorization": "Bearer some_auth_token"
        }
    }
}
```

#### Expected Response Format
The response from the external account generation service should follow this format:

```json
{
    "account_number": "<generated_account_number>",
    "bank_name": "<associated_bank_name>"
}
```

## Benefits

- **Flexibility**: Blnk's agnostic approach to account number generation means it can integrate with various external services, providing flexibility in account management.
- **Ease of Use**: The straightforward JSON structure for account creation and management simplifies the process, making it accessible for developers.
- **Seamless Integration**: By tying accounts to balances, Blnk ensures seamless integration of transaction data, enhancing the financial management capabilities of your application.
