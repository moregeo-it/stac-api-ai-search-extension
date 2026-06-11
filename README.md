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

If certain search criteria from the AI response and the user-provided query parameters are in conflict, the user-provided values takes precedence.

Both returns standard STAC responses payloads, which may be extended by the search critieria selected by the AI reponse.

## `GET /ai-search`

- Method: `GET`
- Path: `/ai-search`

| Parameters  | Type   | Required | Description |
| ----------- | ------ | -------- | ----------- |
| prompt      | string | Yes      | Natural-language search intent (1-500 characters). |
| target_hint | string | No       | Can be one of `items` or `collections`. If omitted, both searches are executed and results are combined. |

The endpoints returns with the following responses depending on the `target_hint`. Successful responses always return native STAC payloads.

### Collections and Items combined (default)

- Content-Type: `application/json` (or `application/geo+json`)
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

Reponses to these endpoints don't change and follow the existing specifications.
They may have an additional property `parameters` (see below)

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
to the response for tracability or other purposes.

In this case, the response contains an additional property `parameters` on the top-level of the JSON document.
It contains the parameters in the same form as if they would've been sent in the request body of a POST search,
see the OpenAPI file for details.

## Security and Operations

- AI provider credentials must be configured server-side only.
- Endpoint should be protected by dedicated rate limits (e.g. SlowAPI + Redis storage recommended for fastapi implementations).
- Provider-side token/rate limits should also be configured as defense-in-depth.

## Contributing

To preview the OpenAPI file, run: `npx @redocly/cli bundle openapi.yaml -o bundled.yaml`

Then you can copy & paste it into your preferred OpenAPI tool, for example <https://editor.swagger.io>.

To lint the OpenAPI file run: `npx @redocly/cli lint openapi.yaml`
