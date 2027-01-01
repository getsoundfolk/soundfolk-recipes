# Project context

Shared list of now-playing recipes for Soundfolk: TOML data files (`stations/<id>.toml`) checked against
saved page excerpts (`fixtures/`), compiled by CI into `recipes.json` that every copy of the app downloads.

## Verification commands

- Targeted test: `recipe-check test stations/<id>.toml` (Rust tool, install command in README.md)
- Full suite: `recipe-check test stations/*.toml`
- Lint / format: `python3 scripts/lint.py`
- Typecheck: none

## Rules

- If the need or an edge case is ambiguous, ask 2 or 3 short questions before coding. Otherwise, go ahead.
- A new or fixed recipe comes with its fixture and a `[[test]]` that fails before the fix and passes after it.
  A recipe without a page (`ignore` only, `schema = 3`) is tested on titles instead: no fixture.
- Touch only the files you need. No new dependency without asking (the scripts use the Python standard
  library only).
- Never read, print or commit secrets or `.env` files.

## Pitfalls and non-obvious decisions

- A recipe's id (its file name) cannot change once merged.
- Recipes are data, not code: one public URL, selectors or JSON paths. No login, token, API key or cookie
  in a recipe.
- Fixtures are excerpts of third-party pages, trimmed to what the test checks (track on air, next one,
  show); `recipe-check fixture` writes them.
- `recipe.schema.json` comes from `recipe-check schema > recipe.schema.json`, never edited by hand.

## Definition of done

Targeted tests and the affected suite green, lint at 0, no debug log and no off-topic change.
