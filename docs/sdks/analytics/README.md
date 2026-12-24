# Analytics

## Overview

### Available Operations

* [retrieve](#retrieve) - Retrieve analytics

## retrieve

Retrieve clicks, leads and sales for the authenticated workspace, as a total, a timeseries or broken down by a dimension such as country or link. Narrow the results with filters such as `linkId`, `domain`, `tagId`, `folderId`, `partnerId` or `customerId`. The response shape depends on the `event` and `groupBy` query parameters.

### Example Usage

<!-- UsageSnippet language="python" operationID="retrieveAnalytics" method="get" path="/analytics" -->
```python
from dub import Dub
from dub.models import operations


with Dub(
    token="DUB_API_KEY",
) as d_client:

    res = d_client.analytics.retrieve(request={
        "event": operations.Event.LEADS,
        "domain": "dub.co",
        "timezone": "America/New_York",
        "city": "New York",
        "device": "Desktop",
        "browser": "Chrome",
        "os": "Windows",
        "referer": "google.com",
        "referer_url": "https://dub.co/blog",
        "query": "metadata['key']:'value'",
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `request`                                                                                  | [operations.RetrieveAnalyticsRequest](../../models/operations/retrieveanalyticsrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `retries`                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                           | :heavy_minus_sign:                                                                         | Configuration to override the default retry behavior of the client.                        |

### Response

**[operations.RetrieveAnalyticsResponseBody](../../models/operations/retrieveanalyticsresponsebody.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| errors.BadRequest          | 400                        | application/json           |
| errors.Unauthorized        | 401                        | application/json           |
| errors.Forbidden           | 403                        | application/json           |
| errors.NotFound            | 404                        | application/json           |
| errors.Conflict            | 409                        | application/json           |
| errors.InviteExpired       | 410                        | application/json           |
| errors.UnprocessableEntity | 422                        | application/json           |
| errors.RateLimitExceeded   | 429                        | application/json           |
| errors.InternalServerError | 500                        | application/json           |
| errors.SDKError            | 4XX, 5XX                   | \*/\*                      |