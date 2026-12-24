# MonthlyTraffic

The partner's monthly traffic.

## Example Usage

```python
from dub.models.components import MonthlyTraffic

value = MonthlyTraffic.ZERO_TO_ONE_THOUSAND

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name                                     | Value                                    |
| ---------------------------------------- | ---------------------------------------- |
| `ZERO_TO_ONE_THOUSAND`                   | ZeroToOneThousand                        |
| `ONE_THOUSAND_TO_TEN_THOUSAND`           | OneThousandToTenThousand                 |
| `TEN_THOUSAND_TO_FIFTY_THOUSAND`         | TenThousandToFiftyThousand               |
| `FIFTY_THOUSAND_TO_ONE_HUNDRED_THOUSAND` | FiftyThousandToOneHundredThousand        |
| `ONE_HUNDRED_THOUSAND_PLUS`              | OneHundredThousandPlus                   |