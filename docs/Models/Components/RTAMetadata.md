# RTAMetadata

Key-value pairs the integrator has stored on each resource involved in the authorization.


## Fields

| Field                               | Type                                | Required                            | Description                         |
| ----------------------------------- | ----------------------------------- | ----------------------------------- | ----------------------------------- |
| `account`                           | array<string, *string*>             | :heavy_minus_sign:                  | Metadata stored on the account.     |
| `card`                              | array<string, *string*>             | :heavy_minus_sign:                  | Metadata stored on the card.        |
| `cardholder`                        | array<string, *string*>             | :heavy_minus_sign:                  | Metadata stored on the cardholder.  |
| `transaction`                       | array<string, *string*>             | :heavy_minus_sign:                  | Metadata stored on the transaction. |