# Code

The error code.

## Example Usage

```python
from dub.models.components import Code

value = Code.BAD_REQUEST

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name                    | Value                   |
| ----------------------- | ----------------------- |
| `BAD_REQUEST`           | bad_request             |
| `UNAUTHORIZED`          | unauthorized            |
| `FORBIDDEN`             | forbidden               |
| `EXCEEDED_LIMIT`        | exceeded_limit          |
| `NOT_FOUND`             | not_found               |
| `CONFLICT`              | conflict                |
| `INVITE_PENDING`        | invite_pending          |
| `INVITE_EXPIRED`        | invite_expired          |
| `UNPROCESSABLE_ENTITY`  | unprocessable_entity    |
| `RATE_LIMIT_EXCEEDED`   | rate_limit_exceeded     |
| `INTERNAL_SERVER_ERROR` | internal_server_error   |
| `SERVICE_UNAVAILABLE`   | service_unavailable     |