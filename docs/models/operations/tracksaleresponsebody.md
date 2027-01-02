# TrackSaleResponseBody

A sale was tracked. `customer` and `sale` can be `null` when an invoice ID or idempotency key is repeated.


## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `event_name`                                                                           | *str*                                                                                  | :heavy_check_mark:                                                                     | N/A                                                                                    |
| `customer`                                                                             | [Nullable[operations.TrackSaleCustomer]](../../models/operations/tracksalecustomer.md) | :heavy_check_mark:                                                                     | N/A                                                                                    |
| `sale`                                                                                 | [Nullable[operations.TrackSaleSale]](../../models/operations/tracksalesale.md)         | :heavy_check_mark:                                                                     | N/A                                                                                    |