# CreatePartnerBannedReason

If the partner was banned from the program, this is the reason for the ban.

## Example Usage

```python
from dub.models.operations import CreatePartnerBannedReason

value = CreatePartnerBannedReason.TOS_VIOLATION

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name                    | Value                   |
| ----------------------- | ----------------------- |
| `TOS_VIOLATION`         | tos_violation           |
| `INAPPROPRIATE_CONTENT` | inappropriate_content   |
| `FAKE_TRAFFIC`          | fake_traffic            |
| `FRAUD`                 | fraud                   |
| `SPAM`                  | spam                    |
| `BRAND_ABUSE`           | brand_abuse             |