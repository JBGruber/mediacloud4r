# Plan: an R client for the Media Cloud v4 API

## Context

Media Cloud replaced its old v2 API (`api.mediacloud.org/api/v2/...`) with a v4 API served
from the web app at `https://search.mediacloud.org/api/`. There is **no published OpenAPI
spec and no reference documentation** — the official "Search API guide" only links to the
Python package and a notebooks repo.

**The real specification is the backend's own source**, not the Python client:
<https://github.com/mediacloud/web-search>. `GET /api/version` reports the deployed
`GIT_REV`, and that commit is public, so the exact deployed routes can be read at any time:

```
curl -s https://search.mediacloud.org/api/version
# {"GIT_REV": "cffc27db...", "now": ..., "version": "3.1.11"}
```

Everything below was read off `mcweb/backend/*/urls.py`, `views.py` and `api.py` at
`cffc27db9f70eb9309e77bb0617990e48d81a0de` and then **checked against the live server**.
Where the Python client and the backend disagree, the backend wins — the client is missing
endpoints and misnames at least one parameter.

Both existing R packages (`mediacloudr` by jandix, `joon-e/mediacloud`) target the retired v2
API and are unusable against v4. The name `mediacloudr` is likely taken — worth picking
something else (`mcr`, `mediacloud4r`, `mcsearchr`) before writing any code.

Authentication is done (see **Auth** below). Everything below assumes a valid token is
available to the internal request builder via `req_token()`.

## Auth (implemented, milestone 1a)

Ported from `atrrr`: the token lives outside the package in an encrypted RDS under
`tools::R_user_dir("mediacloud2", "cache")`, encrypted with a constant key baked into the
source (obfuscation against accidental exposure, not against a reader). `Sys.setenv(MC_TOKEN
= "other.rds")` selects a different file, so multiple identities are just multiple files.

- `auth(token = NULL, overwrite = FALSE)` — exported; opens the account page, prompts via
  `askpass`, saves.
- `save_token()` / `read_token()` / `get_token()` — internal.
- `req_token(req)` — the only thing the rest of the package touches; adds the auth header.

Confirmed against the server, not assumed:

- The header is **`Authorization: Token <key>`**. The backend's `REST_FRAMEWORK` setting uses
  `rest_framework.authentication.TokenAuthentication`, whose keyword is `Token`; DRF *ignores*
  any other scheme rather than erroring, so a wrong scheme degrades to anonymous and 403.
  `httr2::req_auth_bearer_token()` is therefore not usable here — use
  `req_headers_redacted(Authorization = paste("Token", key))`.
- `DEFAULT_PERMISSION_CLASSES` is `IsAuthenticated`, so every endpoint needs the header —
  **except `version`, which answers 200 with no key at all**. That makes `mc_version()` the
  right smoke test for connectivity and a bad one for auth; use `auth/profile` to check a key.
- Failed auth is **403** with a JSON body `{"message": "..."}` (e.g. `"User Not Found"`) — the
  shape `mc_perform()` should surface in its condition.

## Design principles

- `httr2` throughout; one internal request builder, no per-function URL construction.
- Every exported function returns a tibble, never a raw nested list, with the raw response
  kept in a `response` attribute as the escape hatch. (Not "a scalar for count endpoints":
  `total-count` returns two numbers, so it is a one-row tibble too.)
- Function names mirror the API's own nouns so the mapping stays obvious:
  `mc_collections()`, `mc_sources()`, `mc_story_list()`.
- Paging handled inside the functions, with `max_results = Inf` as the default and a
  progress bar for long pulls.
- Dates in and out are R `Date`/`POSIXct`, converted at the boundary.
- Two spellings of "collection id" exist in the API (`collection_id` in the directory,
  `cs` in search). Normalise both to `collection_id` in R. Same for sources: `source_id`.
- Enforce the server's own preconditions client-side where they are cheap to check. At two
  requests a minute, turning a guaranteed 422 into an immediate R error is worth it.

## Internals to build first

| Piece | Notes |
|---|---|
| `mc_req(.endpoint, ...)` | Builds request against `https://search.mediacloud.org/api/`, adds `req_token()` + `Accept: application/json`, user agent, throttle, retry. Trailing slashes matter on directory endpoints — keep them in the endpoint strings. **The formal must be `.endpoint`, not `endpoint`:** the search endpoints take a parameter called `end`, which R partially matches onto an `endpoint` formal, silently stealing the parameter and pushing the path into `...`. Every internal formal is dot-prefixed for that reason. |
| `mc_perform()` | Performs, checks status, parses JSON. **Checks the content type**: an unknown path is answered by the front-end catch-all with 200 and HTML, not 404, so status alone cannot detect a typo'd endpoint. Error payloads use four different keys — `note` (search views), `message` and `error` (auth views), `detail` (DRF) — so try all four. |
| `mc_page_offset()` | Directory paging. DRF `LimitOffsetPagination`, server `PAGE_SIZE` 100: send `limit`/`offset`, response is `{count, next, previous, results}`. Follow the absolute `next` URL the server returns rather than recomputing offsets, and stop when it is empty. Test with `length(nxt) == 0`, not `is.null()`. |
| `mc_page_token()` | Search paging. `search/story-list` returns `pagination_token`; feed it back until it comes back empty. Same `length() == 0` caveat, plus stop on an empty page so a misbehaving server cannot spin the loop forever. |
| `mc_search_params()` | Assembles the shared search parameters (`q`, `start`, `end`, `cs`, `ss`, **`p`**) so the ten search endpoints stay one-liners. Also enforces the server's own requirements client-side — see below. |
| Throttling | **2 requests/minute, confirmed exact** (open question 1). Apply it to `search/*` only; the directory endpoints are not rate limited. An option (`options(mediacloud.rate = ...)`) so staff and `api-high-rate-limit` members can raise it to 100. |

Shared search parameters, from `parse_query_params()` in `mcweb/backend/search/utils.py`:

- `q` — query string (Elasticsearch/Lucene syntax). **Required**; `*` matches everything.
- `start`, `end` — **required**, `YYYY-MM-DD` (`MM/DD/YYYY` also parses, but sending an
  ambiguous date is a bug waiting to happen).
- `cs` — comma-separated collection ids
- `ss` — comma-separated source ids
- `p` — provider, defaults to `onlinenews-mediacloud`. The other value is
  `onlinenews-waybackmachine`.
- `cache` — `t`/`f`/int, controls server-side caching. Not exposed.

Three corrections to the earlier draft of this list, all of which matter:

- **The provider parameter is `p`, not `platform`.** A parameter spelled `platform` is
  accepted and silently ignored — verified live: passing `platform=BOGUS-NOT-A-PLATFORM`
  returns a normal 200 result. Only `search/story` reads `platform`, because it bypasses
  the shared parser (`is_search = FALSE`).
- **At least one of `cs` or `ss` is required** for non-staff accounts:
  `"Must have at least one of 'ss' or 'cs' parameters"`, HTTP 422. So the earlier note
  about warning on an unrestricted search was wrong — it is an error, not a wide search.
  Check it client-side, since a wasted request costs half a minute's budget.
- **`q`, `start` and `end` are all mandatory.** Missing any of them is a 422.

## Endpoints

### Meta

| Endpoint | Method | Params | Returns | Proposed R function |
|---|---|---|---|---|
| `version` | GET | — | `GIT_REV`, `now`, `version` | `mc_version()` |
| `auth/profile` | GET | — | current user + roles | `mc_profile()` |

`mc_profile()` doubles as the "is my key valid" check — useful in `mc_auth()` and in tests.

### Directory

All offset-paged; all return `{count, next, previous, results}`.

| Endpoint | Method | Params | Proposed R function |
|---|---|---|---|
| `sources/collections/` | GET | `name`, `source_id`, `limit`, `offset` | `mc_collections(name = NULL, source_id = NULL)` |
| `sources/collections/{id}/` | GET | — | `mc_collection(id)` |
| `sources/sources/` | GET | `name`, `collection_id`, `limit`, `offset` | `mc_sources(collection_id = NULL, name = NULL)` |
| `sources/sources/{id}/` | GET | — | `mc_source(id)` |
| `sources/feeds/` | GET | `source_id`, `modified_since`, `modified_before`, `limit`, `offset` | `mc_feeds(source_id, modified_since = NULL, modified_before = NULL)` |
| `sources/feeds/details/` | GET | same as above | `mc_feeds(..., details = TRUE)` |

Notes:

- **There is no `platform` parameter on the directory endpoints.** Both viewsets hard-code
  `queryset.filter(platform=Source.SourcePlatforms.ONLINE_NEWS)`, so the API only ever
  returns online news. Nothing to expose.
- `name` search splits on whitespace and ANDs the words, matched case-insensitively
  (collections against `name`; sources against `name`, `label` and alternative domains).
- Non-staff accounts see only `public` collections.
- Results are ordered: collections by `source_count` descending, sources by
  `stories_per_week` descending.
- `modified_since` / `modified_before` are **epoch seconds**, not ISO dates. Accept `Date`
  or `POSIXct` in R and convert with `as.numeric()`.
- `sources/feeds/details/` nests its payload under a `feeds` key instead of `results` —
  handle that special case in the parser rather than exposing it.
- `last_story` is serialised as **`"MM/YYYY"`** by the source list and retrieve endpoints
  (`SourcesViewSerializer` sets `format="%m/%Y"`), not as a timestamp. Anchor it to the
  first of the month.
- Timestamps are not consistently formatted: the directory endpoints send
  `2026-03-07T02:23:46.048704Z`, the search endpoints
  `2026-08-31 10:22:32.862178+00:00`. Both are UTC; the parser has to take either.
- Unlisted but present, should we ever want them: `sources/collections/featured`,
  `sources/collections/geo_collections`, `sources/sources-collections/`,
  `sources/alternative-domains/`, and the RSS-fetcher proxies `sources/feeds/stories`,
  `sources/feeds/history` and `sources/feeds/fetch`.

### Search

Every endpoint here takes the shared search parameters above, plus what is listed.

| Endpoint | Method | Extra params | Result key | Proposed R function |
|---|---|---|---|---|
| `search/total-count` | GET | — | `count$relevant`, `count$total` | `mc_story_count()` |
| `search/count-over-time` | GET | — | `count_over_time$counts` | `mc_count_over_time()` |
| `search/count-by-source-over-interval` | GET | `interval` | `source-interval-attention` | `mc_count_by_source(interval =)` |
| `search/story-list` | GET | `expanded`, `randomize`, `pagination_token`, `sort_order`, `page_size` | `stories` + `pagination_token` | `mc_story_list()` |
| `search/sample` | GET | `limit` | `sample` | `mc_story_sample()` |
| `search/story` | GET | `storyId`, `platform` | `story` | `mc_story(id)` |
| `search/words` | GET | `limit` | `words` | `mc_words()` |
| `search/sources` | GET | `limit` | `sources` | `mc_attention_by_source()` |
| `search/languages` | GET | `limit` | `languages` | `mc_languages()` |

Notes:

- **`search/count-by-source-week` does not exist.** It is not in
  `mcweb/backend/search/urls.py`, and neither is a `source-week-attention` key anywhere in
  the backend. The Python client's method for it is dead. Use
  `count-by-source-over-interval` with `interval = "week"`, which is its default anyway.
- `interval` is one of `day`, `week`, `month`, `year`; anything else is a 400. The server
  also refuses a query whose sources × buckets exceeds `MAX_2D_AGG_BUCKETS`.
- `total-count` returns **two** numbers, `{"count": {"relevant": N, "total": M}}` — the
  matching count and the count of everything in those sources over that period. So the
  "scalar for count endpoints" idea in the design principles does not survive contact:
  return a one-row tibble with both.
- `count-over-time` returns `{counts: [{date, count, total_count, ratio}], total,
  normalized_total}`. Keep the two totals as attributes.
- `story-list` fields, confirmed live: `id`, `title`, `url`, `publish_date`,
  `indexed_date`, `language`, `media_name`, `media_url`. `id` is a hex digest, not a
  number. Parse `publish_date` to `Date` and `indexed_date` to `POSIXct`.
- `expanded` and `randomize` are **staff only** and compared against the *string* `"1"`.
  Verified live: a normal account gets 403 `"You are not permitted to fetch \`expanded\`
  stories."` Document them as likely to fail; never default them on.
- **`sample` takes no `fields` parameter.** Nothing in the backend reads one — the Python
  client's argument goes nowhere. The server returns 10 stories.
- `search/sources` passes its own limit positionally, so a `limit` parameter would collide
  with it. Don't expose one.
- `search/story` is the odd one out: it parses with `is_search = FALSE`, so it takes
  neither `q` nor a date range — just `storyId` and `platform`. Non-staff accounts have
  the `text` field stripped from the response.
- Also present and unlisted: `search/providers`, `search/requests` (staff only),
  `search/savedsearch/`, and a family of `search/download-*-csv` endpoints.

### Write endpoints (unverified)

The Python client's request helper supports POST, PATCH and DELETE, but exposes no methods
that use them. The web app clearly creates and edits sources, collections and feeds through
this same API, so those routes exist and are gated by an editor role. Out of scope for v1;
if it turns out you need it, `sources/sources/` (POST) and `sources/sources/{id}/`
(PATCH/DELETE) are the obvious first things to probe with a key that has the role.

## Convenience layer

Thin wrappers worth having on top, since they're what people actually want:

- `mc_collection_sources(collection_id)` — full source list for a collection as a tibble,
  paging handled. This is the "give me every German newspaper" call, and the reason for
  the package.
- `mc_find_collections(country)` — `mc_collections(name = country)` filtered to
  `online_news`, so `mc_find_collections("Germany")` returns the national and
  state-and-local collections with their ids in one row each.
- `mc_stories()` — `mc_story_list()` with paging looped to `max_results`, so users never
  touch `pagination_token`.

## Testing and docs

- Recorded fixtures so the suite runs on CRAN without a key. Used `httr2::with_mocked_responses()`
  rather than `httptest2`: it needs no fixture-path-mirrors-URL layout and no extra
  dependency, and the fixtures stay plain JSON files that are readable on their own.
- Serve fixtures as **recorded bytes**, not re-encoded from a parsed object: a round trip
  through jsonlite turns a JSON `null` into `{}`, which is exactly the distinction the
  paging code has to get right. Two paging bugs hid behind that.
- Record fixtures against a small, stable collection so they don't churn, and make each one
  a *complete* page (`next: null`) unless the test is specifically about paging — a fixture
  with a live `next` link pages forever under an always-the-same mock.
- One vignette: "Getting every source in a country collection", using Germany as the
  worked example. A second on story search and counts.
- pkgdown site, GitHub Actions for R CMD check on the usual three platforms.
- Because there's no upstream spec, add a `NEWS.md` note about which commit of
  `mediacloud/api-client` the endpoint list was derived from, so drift is traceable.

## Open questions

1. ~~Real server-side rate limit — the client's 2/minute may be conservative or may be
   exact.~~ **Answered:** it is exact, and it is per user. `mcweb/util/ratelimit_callables.py`
   defines `query_rate()`, which the `@ratelimit(key="user", ...)` decorator on every search
   view consults:

   - web UI calls (session auth) — **no limit**
   - staff, or members of the `api-high-rate-limit` group — **100/minute**
   - everyone else, which includes all token users — **2/minute**

   Crucially the decorator is only on `/api/search/*`. The directory endpoints
   (`/api/sources/*`) carry **no rate limit at all**, so throttling them would be pure
   slowdown. There is also a separate weekly **quota** (`QUOTA_DEFAULT_MEDIA_CLOUD`, 4000)
   and endpoints cost different amounts: 1 hit for `total-count`, `story-list` and `sample`,
   2 for `languages`, 4 for `words`, `sources` and `count-by-source-over-interval`.
2. ~~Does the DRF backend expose a schema endpoint (`/api/schema/`, `/api/docs/`)?~~
   **Answered: no.** `/api/schema/`, `/api/docs/`, `/api/redoc/`, `/api/openapi.json` and
   `/api/swagger.json` all answer **200 with the web app's HTML page**, because
   `mcweb/urls.py` ends in a catch-all `re_path(r'^(?:.*)/?', include('frontend.urls'))`.
   `DEFAULT_RENDERER_CLASSES` is JSON-only outside DEBUG, so there is no browsable API
   either. The endpoint table stays hand-maintained — but see the Context section: the
   deployed commit is knowable, so it is auditable rather than guesswork.

   This catch-all has a consequence for the client: **a mistyped endpoint returns 200 and
   HTML, never 404**. `mc_perform()` therefore checks the content type rather than trusting
   the status code.
3. ~~Whether `count`, `next` and `previous` are reliably present on every directory response
   or only on some.~~ **Answered:** the backend sets `DEFAULT_PAGINATION_CLASS` to DRF's
   `LimitOffsetPagination` with `PAGE_SIZE` 100, so all four keys are always present on
   paginated list endpoints. `sources/feeds/details/` is still the odd one out.
4. Whether collection ids are stable over time — they're the primary key users will hard-code
   in scripts.

## Milestones

1. **Skeleton** — package structure, auth ported from `atrrr`, `mc_req()`, `mc_version()`,
   `mc_profile()`. Proves the token works end to end.
   - [x] Package structure, `mc_auth()`, token storage, `req_token()`, first test.
   - [x] `req_token()` sends `Authorization: Token <key>` via `req_headers_redacted()`, so the
         key stays out of printed requests and verbose output.
   - [x] Reject an empty/cancelled token before writing it.
   - [x] Session cache in `the$MC_TOKEN`, so repeat calls don't re-read the file.
   - [x] A supplied or freshly typed token replaces the stored one; empty tokens are refused.
   - [x] `req_token()` aborts with "run `mc_auth()`" when nothing is stored, instead of
         sending the header `"Token "` and letting the server answer with an opaque 403.
   - [x] Tests run against a temp cache (`R_USER_CACHE_DIR`), never the user's real one.
   - [x] `mc_req()`, `mc_perform()`, `mc_version()`, `mc_profile()`.
   - [x] `.endpoint` dot-prefixing, after `end` was silently eaten by partial matching.
   - [x] Content-type check, since the catch-all route makes a typo look like a 200.

   `R CMD check` is clean (0 errors, 0 warnings, 0 notes).
2. **Directory** — all six directory endpoints plus offset paging and
   `mc_collection_sources()`. At this point the package is already useful.
   - [x] `mc_page_offset()`, following the server's `next` URL.
   - [x] `mc_collections()`, `mc_collection()`, `mc_sources()`, `mc_source()`, `mc_feeds()`
         (including `details = TRUE`).
   - [x] `mc_find_collections()`, `mc_collection_sources()` — the latter takes an id or an
         unambiguous collection name, and refuses to guess between several matches.
3. **Search** — shared parameter builder, count endpoints, then `story-list` with token
   paging.
   - [x] `mc_search_params()` with client-side validation of `q`, dates and `cs`/`ss`.
   - [x] All nine live search endpoints (the tenth, `count-by-source-week`, does not exist).
   - [x] `mc_page_token()` for `story-list`, with `max_results`.
   - [x] Throttle scoped to `search/*` only.
4. **Polish** — tibble coercion everywhere, date parsing, error messages, vignettes,
   pkgdown, CI.
   - [x] `as_tbl()` handling missing keys, nulls and nested values.
   - [x] Date parsing for all three formats the API uses.
   - [x] Error messages lifting `note`/`message`/`detail`/`error` out of the body.
   - [x] Test suite (150 tests) running offline against fixtures recorded from the live API.
   - [x] `NEWS.md` recording the backend commit the endpoint list was derived from.
   - [ ] Vignettes: "every source in a country collection", and story search and counts.
   - [ ] pkgdown site, GitHub Actions for `R CMD check`.
5. **Optional** — write endpoints, if the editor role turns out to be available.
   Confirmed to exist: the sources, collections, feeds and alternative-domains routes are
   DRF `ModelViewSet`s, so POST/PATCH/DELETE are all wired up and gated by
   `IsGetOrIsStaffOrContributor`. Also POST-only: `collections/copy-collection`,
   `sources/upload_sources`, `sources/rescrape-feeds`.
