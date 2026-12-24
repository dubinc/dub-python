# Trigger

The type of trigger method: link click, QR scan, page view, deep link or direct attribution

## Example Usage

```python
from dub.models.components import Trigger

value = Trigger.QR

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `QR`       | qr         |
| `LINK`     | link       |
| `PAGEVIEW` | pageview   |
| `DEEPLINK` | deeplink   |
| `DIRECT`   | direct     |