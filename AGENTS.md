# AGENTS.md

## INWX API
- Use only the INWX JSON-RPC API, through the `aioinwx` library. Do not use the XML-RPC API.
- Do not guess the shape of API responses. Rely only on verified response formats and mark anything unverified as such.

## aioinwx version
- `aioinwx` is pinned to a commit hash in two places: `custom_components/inwx/manifest.json` and `requirements_test.txt`. When updating the library, change both to the same hash.

## Testing
- Try new versions in a separate Home Assistant test instance first, never directly in a production instance.
