# ProgramApplicationCreatedEventDefaultPayoutMethod

The partner's default payout method. Connect: Bank account payouts via Stripe Connect; Stablecoin: USDC payouts directly to a crypto wallet; PayPal: Payouts via PayPal

## Example Usage

```python
from dub.models.components import ProgramApplicationCreatedEventDefaultPayoutMethod

value = ProgramApplicationCreatedEventDefaultPayoutMethod.CONNECT

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name         | Value        |
| ------------ | ------------ |
| `CONNECT`    | connect      |
| `STABLECOIN` | stablecoin   |
| `PAYPAL`     | paypal       |
| `TREMENDOUS` | tremendous   |
| `WIRE`       | wire         |