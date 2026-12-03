# STAC API - AI-Search Extension

- **Title:** AI Search
- **OpenAPI specification:** [openapi.yaml](openapi.yaml)
- **Conformance Classes:**
  - <https://stac-extensions.moregeo.it/v0.1.0/extensions/ai-search> - Adds an `/ai-search` endpoint.
  - <https://stac-extensions.moregeo.it/v0.1.0/item-search#ai-search> - Additional `prompt` parameter on `/search`.
  - <https://stac-extensions.moregeo.it/v0.1.0/ogcapi-features#ai-search> - Additional `prompt` parameter on `/collections/{collectionId}/items`.
  - <https://stac-extensions.moregeo.it/v0.1.0/collection-search#ai-search> - Additional `prompt` parameter on `/collections`.
- **[Extension Maturity Classification](https://github.com/radiantearth/stac-api-spec/tree/main/README.md#maturity-classification):** Proposal
- **Scope:**
  - STAC API - Core
  - STAC API - Collection Search
  - STAC API - Item Search
  - STAC API - Features
- **Dependencies:** (any of)
  - [STAC API - Collection Search](https://github.com/stac-api-extensions/collection-search)
  - [STAC API - Item Search](https://github.com/radiantearth/stac-api-spec/tree/v1.0.0/item-search)
  - [STAC API - Features](https://github.com/radiantearth/stac-api-spec/tree/v1.0.0/ogcapi-features)
- **Owner:** @saidy-moregeo

## Summary

The AI-Assisted Search extension adds two capabilities to a STAC API:

1. A new GET endpoint at `/ai-search` that accepts a natural-language prompt, translates it into a search result using a configured AI provider.
2. A new `prompt` on the existing `/search`, `/collections`, and `/collections/{collectionId}/items` endpoints. When `prompt` is provided, the server translates the natural language prompt value into a search result.

If certain search criteria from the AI response and the user-provided query parameters are in conflict, the user-provided values take precedence (see [Parameter precedence](#parameter-precedence)).

Both return standard STAC response payloads, which may be extended by the search criteria selected by the AI response.

## Parameter precedence

When `prompt` is combined with other request parameters, precedence is resolved per parameter, with two family rules:

1. A user-supplied parameter always wins: the AI-derived value for that parameter is discarded.
2. **Spatial family:** `bbox` and `intersects` form one family. If the user supplied either of them, both AI-derived spatial parameters are discarded. Servers must never emit both.
3. **Filter family:** `filter` and `filter-lang` form one family. If the user supplied a filter (or filter language), the AI-derived filter is discarded entirely — it must not be combined (e.g. with a CQL2 `and`) with the user's filter, since narrowing the user's explicit query is not precedence. Servers may offer opt-in `and`-composition as a non-default configuration.

The `prompt` parameter itself is consumed by the server and is never forwarded to the underlying search backend.

## `GET /ai-search`

- Method: `GET`
- Path: `/ai-search`

| Parameters  | Type   | Required | Description |
| ----------- | ------ | -------- | ----------- |
| prompt      | string | Yes      | Natural-language search intent (1-500 characters). |
| target_hint | string | No       | Can be one of `items` or `collections`. If omitted, both searches are executed and results are combined. |

The endpoints returns with the following responses depending on the `target_hint`. Successful responses always return native STAC payloads.

### Collections and Items combined (default)

- Content-Type: `application/geo+json`
- Target hint: absent

Combines item search and collection search in one request and response.

```json
{
    "type": "FeatureCollection",
    "collections": [...],
    "features": [...],
    "links": [...],
}
```

### Items only

- Content-Type: `application/geo+json`
- Target hint: `items`

Returns a GeoJSON FeatureCollection conforming to the STAC `ItemCollection` schema.

```json
{
    "type": "FeatureCollection",
    "features": [...],
    "links": [...],
}
```

### Collections only

- Content-Type: `application/json`
- Target hint: `collections`

Returns a STAC Collections response object.

```json
{
    "collections": [...],
    "link": [...]
}
```

### Example

```http
GET /ai-search?prompt=Sentinel-2 scenes over Münster with less than 10% cloud cover in the summer 2023&target_hint=items
```

Note: The query parameter values in this and all following `GET` examples should be URL-encoded. We don't encode them here for readability.

### Pagination

`/ai-search` accepts no pagination parameters of its own. Continuation happens through the server's normal search endpoints via **synthesized standard STAC links**, so a generic STAC client pages with no AI-specific code and no repeated AI translation:

- For `target_hint=items`, responses carry continuation links (`rel` of `next`/`prev`) targeting `POST /search`. Each link's `body` is **complete** — the translated search parameters plus the server's opaque pagination cursor — and carries no `merge` flag and never the `prompt`. Following it is a plain item search; from there the server's native pagination takes over.
- For `target_hint=collections`, responses carry continuation links targeting `GET /collections`, with the translated collection-search parameters and the opaque cursor in the query string.
- The [`parameters`](#selected-ai-parameters-in-the-responses) echo equals an items continuation link's `body` minus the cursor, so clients can also re-issue it directly as a standard `POST /search` request.
- A response without a continuation link means the result set is exhausted.

**Combined responses (no `target_hint`) carry no continuation links in v0.1.0.** This is a known gap while combined-mode paging semantics are under discussion: a combined-shaped page 2 would require two independent cursors on a single link, which conflicts with STAC's stateless single-cursor pagination. A combined response is a first-look overview — the first page of matching items plus matching collections up to the collections limit. To page deeper, clients use `target_hint=items` / `target_hint=collections`, or re-issue the echoed `parameters` against `POST /search`.

The prompt-extended standard endpoints (`/search`, `/collections`, `/collections/{collectionId}/items`) paginate natively per their own conformance classes; servers should cache prompt translations since paging links on those endpoints retain the `prompt` parameter.

## Existing endpoints extended with `prompt`

The following existing STAC endpoints are extended by this specification to accept the
`prompt` parameter. Each endpoint continues to support its existing methods and parameters as
defined by the respective STAC conformance class:

| Endpoint                            | Methods    | Scope     |
| ----------------------------------- | ---------- | --------- |
| `/search`                           | GET / POST | STAC API (Item Search) |
| `/collections`                      | GET / POST | STAC API (Collection Search) |
| `/collections/{collectionId}/items` | GET        | STAC API (Features) |

| Parameters | Type   | In                                | Description |
| ---------- | ------ | --------------------------------- | ----------- |
| prompt     | string | query (GET) / request body (POST) | Natural-language search intent (1-500) |

Responses to these endpoints don't change and follow the existing specifications.
They may have an additional property `parameters` (see below).

Notes:

- `target_hint` is a `/ai-search`-only parameter; it is not added to the existing endpoints (the endpoint itself determines the target).
- `prompt` on `POST /collections` applies only where a server implements a collection-search POST endpoint; it is not part of the core collection-search conformance, and servers whose `POST /collections` is owned by the Transactions extension are conformant with GET-only prompt support on `/collections`.
- Servers advertising the corresponding conformance classes should note that the optional `parameters` member is an extra top-level member on otherwise standard payloads; response validation must tolerate it.

### Example for GET requests

```http
GET /search?prompt=Landsat 8 scenes over the Amazon with cloud cover below 5% in 2022
```

### Example for POST requests

```http
POST /search

{
  "prompt": "Landsat 8 scenes over the Amazon with cloud cover below 5% in 2022"
}
```

## Selected AI parameters in the responses

Implementors can choose to add the selected AI parameters (e.g. the selected date/time and bounding box)
to the response for traceability or other purposes.

In this case, the response contains an additional property `parameters` on the top-level of the JSON document.
It contains the parameters in the same form as if they would've been sent in the request body of a POST search,
see the OpenAPI file for details.

Semantics:

- `parameters` is always a **single** searchBody object — including for combined responses, where the collection search executes a projection of the same parameters. A split shape such as `{"items": ..., "collections": ...}` is not conformant.
- `parameters` echoes the AI-derived parameters that were **actually applied** to the executed search — after user precedence and after dropping parameters the server cannot execute. It therefore never contains user-supplied values, and a parameter the user overrode does not appear in it.

## Error codes

In addition to the HTTP status codes, error responses should carry a machine-readable `code` in the error body:

| Status | Code | Meaning |
| ------ | ---- | ------- |
| 400 | `AI_SEARCH_PROMPT_EMPTY` | Prompt is empty (possibly after sanitization). |
| 400 | `AI_SEARCH_PROMPT_TOO_LONG` | Prompt exceeds the server's configured maximum length. |
| 429 | `AI_SEARCH_RATE_LIMITED` | The server's dedicated AI-search rate limit was exceeded. |
| 429 | `AI_SEARCH_PROVIDER_RATE_LIMITED` | The upstream AI provider's rate/usage limit was exceeded. |
| 502 | `AI_SEARCH_TRANSLATION_FAILED` | The AI provider failed to produce a usable translation. |
| 502 | `AI_SEARCH_TRANSLATION_TIMEOUT` | The AI provider did not respond within the server's budget. |
| 503 | `AI_SEARCH_PROVIDER_CONFIG_INVALID` | AI provider settings are missing or rejected. |
| 503 | `AI_SEARCH_NOT_INSTALLED` | The server enables the extension but lacks its runtime dependencies. |

Provider internals (raw provider error messages) should not be leaked in response bodies.

## Landing page

Servers may add a link with `rel: "ai-search"` and `href` pointing at the `/ai-search` endpoint to the landing page.

## Security and Operations

- AI provider credentials must be configured server-side only.
- Endpoint should be protected by dedicated rate limits (e.g. SlowAPI + Redis storage recommended for fastapi implementations).
- Provider-side token/rate limits should also be configured as defense-in-depth.

## Contributing

To preview the OpenAPI file, run: `npx @redocly/cli bundle openapi.yaml -o bundled.yaml`

Then you can copy & paste it into your preferred OpenAPI tool, for example <https://editor.swagger.io>.

To lint the OpenAPI file run: `npx @redocly/cli lint openapi.yaml`
