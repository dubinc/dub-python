# ProgramApplicationSubmittedEventStatus

The status of the partner's enrollment in the program.

## Example Usage

```python
from dub.models.components import ProgramApplicationSubmittedEventStatus

value = ProgramApplicationSubmittedEventStatus.PENDING

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name          | Value         |
| ------------- | ------------- |
| `PENDING`     | pending       |
| `APPROVED`    | approved      |
| `REJECTED`    | rejected      |
| `INVITED`     | invited       |
| `DECLINED`    | declined      |
| `DEACTIVATED` | deactivated   |
| `BANNED`      | banned        |
| `ARCHIVED`    | archived      |