# ApproveBountySubmissionStatus

The status of the submission

## Example Usage

```python
from dub.models.operations import ApproveBountySubmissionStatus

value = ApproveBountySubmissionStatus.DRAFT

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name                 | Value                |
| -------------------- | -------------------- |
| `DRAFT`              | draft                |
| `SUBMITTED`          | submitted            |
| `APPROVED`           | approved             |
| `REJECTED`           | rejected             |
| `PARTIALLY_APPROVED` | partiallyApproved    |