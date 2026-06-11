# STAC API - AI-Search Extension

- **Title:** AI Search
- **OpenAPI specification:** [openapi.yaml](openapi.yaml)
- **Conformance Classes:**
    - <https://api.stacspec.org/v1.0.0/extensions/ai-search> - Conformance to the `/ai-search` endpoint.
    - <https://api.stacspec.org/v1.0.0-rc.1/item-search#ai-prompt> - Conformance to the `aiPrompt` parameter on `/search`.
    - <https://api.stacspec.org/v1.0.0-rc.1/ogcapi-features#ai-prompt> - Conformance to the `aiPrompt` parameter on `/collections/{collectionId}/items`.
    - <https://api.stacspec.org/v1.0.0-rc.1/collection-search#ai-prompt> - Conformance to the `aiPrompt` parameter on `/collections`.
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

1. A new GET endpoint at `/ai-search` that accepts a natural-language prompt, translates it into STAC search parameters using a configured AI provider, executes the selected STAC search operation, and returns a native STAC response.
2. A new `aiPrompt` on the existing `/search`, `/collections`, and `/collections/{collectionId}/items` endpoints. when `aiPrompt` is provided, the server translates the natural language prompt value into STAC search parameters and uses the translated parameters to execute the search, overriding other search parameters if supllied buy the client in the same request.

Neither capability exposes the AI translation explaination or output results to the client. Both returns only standard STAC responses payloads

## Endpoints

### New `/ai-search`
    - Method: GET only
    - Path: /ai-search
    - Content-Type: application/json / application/geo+json

### Existing enpoints extended with `aiPrompt`

The following existing STAC endpoints are extended by this specification to accept the
q parameter. Each endpoint continues to support its existing methods and parameters as
defined by the respective STAC conformance class:

| Endpoint | Methods | STAC Spec |
| -------- | ------- | --------- |
| `/search` | GET/POST | STAC API (Item Search)
| `/collections` | GET/POST | STAC API (Collection Search)
| `/collections/{collectionId}/items` | GET | STAC API (Features)

## Request

`/ai-search` parameters

| Parameters | Type | Required | Description |
| ---------- | ---- | -------- | ----------- |
| prompt | string | Yes | Natural-language search intent (1-500) |
| target_hint | string | No | One of items or collections. when omitted, both searches are executed and results are combined |

**Example:** 

`GET /ai-search?prompt=Sentinel-2 scenes over Kiel with less than 10% cloud cover in the summer 2023&target_hint=items`

`aiPrompt` parameter on existing endpoints

| Parameters | Type | In | Description |
| ---------- | ---- | -- | ----------- |
| q | string | query (GET) / request body (POST) | Natural-language search intent (1-500) |

When q is present, the server translates the value into STAC query parameters and
executes the search using the translated parameters. Any other parameters supplied by the
client in the same request (e.g. bbox, datetime, collections, filter) are ignored.

**Example:**

`GET /search?aiPrompt=Landsat 8 scenes over the Amazon with cloud cover below 5% in 2022`

```json
{
  "aiPrompt": "Landsat 8 scenes over the Amazon with cloud cover below 5% in 2022"
}
```
## Response

Success response always returns native STAC payload. The specific shape depends on which operation was executed.

- Items only (`target_hint=items` or `aiPrompt` on `/search` / `collections/{collectionId}/items`) returns a GeoJSON FeatureCollection conforming to the STAC `ItemCollection` schema.
    ```json
    {
        "type": "FeatureCollection",
        "features": [...],
        "links": [...],
    }
    ```

    content-type: `application/geo+json`

- Collection only (`target_hint=collections` or `aiPrompt` on `/collections`) returns a STAC `Collections` response object.
    ```json
    {
        "collections": [...],
        "link": [...]
    }
    ```

    content-type: `application/json`

- Combined (`no target_hint` on `/ai-search`) both item search and collection search are executed and a combination of both results is returned.
    ```json
    {
        "items": {
            "type": "FeatureCollection",
            "features": [...],
            "links": [...],
        },
        "collections": {
            "collections": [...],
            "link": [...]
        }
    }
    ```

    content-type: `application/json`

***Note:** The override behaviour is intentional as `aiPrompt` is designed as a standalone search mode.

## Security and Operations

- AI provider credentials must be configured server-side only.
- Endpoint should be protected by dedicated rate limits (SlowAPI + Redis storage recommended for fastapi implemetation).
- Provider-side token/rate limits should also be configured as defense-in-depth.