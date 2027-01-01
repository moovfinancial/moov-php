# SendFunds

Underwriting data for the send-funds capabilities, grouped by payment method.


## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `ach`                                                                               | [?Components\SendFundsAch](../../Models/Components/SendFundsAch.md)                 | :heavy_minus_sign:                                                                  | Underwriting data for the `send-funds.ach` capability.                              |
| `pushToCard`                                                                        | [?Components\SendFundsPushToCard](../../Models/Components/SendFundsPushToCard.md)   | :heavy_minus_sign:                                                                  | Underwriting data for the `send-funds.push-to-card` capability.                     |
| `rtp`                                                                               | [?Components\SendFundsRtp](../../Models/Components/SendFundsRtp.md)                 | :heavy_minus_sign:                                                                  | Underwriting data for the `send-funds.rtp` capability.                              |
| `instantBank`                                                                       | [?Components\SendFundsInstantBank](../../Models/Components/SendFundsInstantBank.md) | :heavy_minus_sign:                                                                  | Underwriting data for the `send-funds.instant-bank` capability.                     |
| `wire`                                                                              | [?Components\SendFundsWire](../../Models/Components/SendFundsWire.md)               | :heavy_minus_sign:                                                                  | Underwriting data for the `send-funds.wire` capability.                             |