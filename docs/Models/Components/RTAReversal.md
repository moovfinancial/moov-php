# RTAReversal

Details of an authorization reversal.


## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `type`                                                                   | [Components\RTAReversalType](../../Models/Components/RTAReversalType.md) | :heavy_check_mark:                                                       | Indicates whether a reversal undoes all or part of an authorization.     |
| `amount`                                                                 | [?Components\AmountDecimal](../../Models/Components/AmountDecimal.md)    | :heavy_minus_sign:                                                       | The amount reversed.                                                     |