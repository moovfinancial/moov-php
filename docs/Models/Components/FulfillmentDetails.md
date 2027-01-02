# FulfillmentDetails

Details about how the business fulfills orders.


## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `hasPhysicalGoods`                                                         | *bool*                                                                     | :heavy_check_mark:                                                         | Whether the business sells physical goods.                                 |
| `isShippingProduct`                                                        | *bool*                                                                     | :heavy_check_mark:                                                         | Whether the business ships products to its customers.                      |
| `shipmentDurationDays`                                                     | *int*                                                                      | :heavy_check_mark:                                                         | The typical number of days it takes to ship an order.                      |
| `returnPolicy`                                                             | [Components\ReturnPolicyType](../../Models/Components/ReturnPolicyType.md) | :heavy_check_mark:                                                         | The business's return policy.                                              |