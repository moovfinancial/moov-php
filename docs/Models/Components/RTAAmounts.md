# RTAAmounts

The amounts involved in an authorization. An amount is omitted when it does not apply.


## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `requested`                                                           | [?Components\AmountDecimal](../../Models/Components/AmountDecimal.md) | :heavy_minus_sign:                                                    | The currency-converted transaction amount to decide on.               |
| `transaction`                                                         | [?Components\AmountDecimal](../../Models/Components/AmountDecimal.md) | :heavy_minus_sign:                                                    | The amount in the currency the merchant submitted the transaction in. |
| `billing`                                                             | [?Components\AmountDecimal](../../Models/Components/AmountDecimal.md) | :heavy_minus_sign:                                                    | The amount in the currency the cardholder is billed in.               |
| `settlement`                                                          | [?Components\AmountDecimal](../../Models/Components/AmountDecimal.md) | :heavy_minus_sign:                                                    | The amount in the currency the transaction settles in.                |
| `fees`                                                                | [?Components\AmountDecimal](../../Models/Components/AmountDecimal.md) | :heavy_minus_sign:                                                    | Fees charged on the transaction.                                      |
| `cashback`                                                            | [?Components\AmountDecimal](../../Models/Components/AmountDecimal.md) | :heavy_minus_sign:                                                    | The cashback amount.                                                  |
| `cumulative`                                                          | [?Components\AmountDecimal](../../Models/Components/AmountDecimal.md) | :heavy_minus_sign:                                                    | The running total of amounts for the authorization so far.            |