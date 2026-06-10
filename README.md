# STAC API - AI-Search Extension

- **Title:** AI Search
- **OpenAPI specification:** [openapi.yaml](openapi.yaml)
- **Conformance Classes:**
    - <https://api.stacspec.org/v1.0.0/extensions/ai-search>
- **[Extension Maturity Classification](https://github.com/radiantearth/stac-api-spec/tree/main/README.md#maturity-classification):** Proposal
- **Scope:**
    - STAC API - Core
- **Owner:** @saidy-moregeo

## Summary

The AI-Assisted Search extension adds a GET endpoint at `/ai-search` that accepts a natural-language prompt, translates it into STAC search parameters using a configured AI provider, executes the selected STAC search operation, and returns a native STAC response.

The endpoint does not return neither an explaination or output of the AI translation in the response body. It returns only the standard STAC response payload for the executed operation.

## Endpoint

- Method: GET
- Path: /ai-search
- Content-Type: application/json

## Request

Required fields:

- prompt: Natural-language query string.

Optional fields:

- target_hint: One of items or collections and when not set returns both items and collections.

Target selection rules:

- If target_hint is provided, the response matches the target.
- If target_hint is omitted, response will be a combination of both items and collections.

## Response

Success response returns native STAC payload from one of the following based on the target_hint:

- Item search: Response will be a list ItemCollection.
- Collection search: Response will be a list of Collections.

## Security and Operations

- AI provider credentials must be configured server-side only.
- Endpoint should be protected by dedicated rate limits (SlowAPI + Redis storage recommended for fastapi implemetation).
- Provider-side token/rate limits should also be configured as defense-in-depth.