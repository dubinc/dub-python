# ResponseBodyPaymentProcessor

The payment processor via which the sale was made.

## Example Usage

```python
from dub.models.operations import ResponseBodyPaymentProcessor

value = ResponseBodyPaymentProcessor.STRIPE

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `STRIPE`       | stripe         |
| `SHOPIFY`      | shopify        |
| `POLAR`        | polar          |
| `PADDLE`       | paddle         |
| `APPLE`        | apple          |
| `REVENUECAT`   | revenuecat     |
| `LEMONSQUEEZY` | lemonsqueezy   |
| `DUB`          | dub            |
| `CUSTOM`       | custom         |