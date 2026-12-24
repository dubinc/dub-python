# CreatePartnerRejectionReason

Preset reason when the application was rejected.

## Example Usage

```python
from dub.models.operations import CreatePartnerRejectionReason

value = CreatePartnerRejectionReason.NEEDS_MORE_DETAIL

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name                         | Value                        |
| ---------------------------- | ---------------------------- |
| `NEEDS_MORE_DETAIL`          | needsMoreDetail              |
| `DOES_NOT_MEET_REQUIREMENTS` | doesNotMeetRequirements      |
| `NOT_THE_RIGHT_FIT`          | notTheRightFit               |
| `OTHER`                      | other                        |