# Public statistics API quick start

The API gives you the published drop statistics in JSON and requires no account. Start with the [live Statistics API reference](https://gw2drops.com/api). The [OpenAPI document](https://gw2drops.com/api/openapi.json) is the machine-readable reference for operations, parameters, schemas, and responses. Use the operations listed on the public reference page for integrations.

Fetch the published statistics with one request.

```sh
curl --include https://gw2drops.com/v1/stats
```

Read the status and headers before handling the JSON. All public statistics routes share a rate limit per client address. Keep the response and its `ETag`, and send the tag in `If-None-Match` when rechecking that URL. On `304 Not Modified`, reuse your cached response. On `429 Too Many Requests`, wait for the interval in `Retry-After`. Check the live reference for the current limit and other response details.

The public statistics use [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Credit the data as **Data from gw2drops.com** and see the [Terms of Service](https://gw2drops.com/tos) for details.
