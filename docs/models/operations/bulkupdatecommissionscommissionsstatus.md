# BulkUpdateCommissionsCommissionsStatus

The current status of the commission.

## Example Usage

```python
from dub.models.operations import BulkUpdateCommissionsCommissionsStatus

value = BulkUpdateCommissionsCommissionsStatus.PENDING

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `PENDING`   | pending     |
| `PROCESSED` | processed   |
| `PAID`      | paid        |
| `REFUNDED`  | refunded    |
| `DUPLICATE` | duplicate   |
| `FRAUD`     | fraud       |
| `CANCELED`  | canceled    |
| `HOLD`      | hold        |