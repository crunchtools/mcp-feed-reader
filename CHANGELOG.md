# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/) and this project adheres to
[Semantic Versioning](https://semver.org/).

Entries prior to 2026-09-19 are back-filled from GitHub Release notes (RT #1484).

## [Unreleased]

### Changed

- ci.yml's `gate` job gains `id-token: write`, so sdlc's scott-rules check can ask the Ashigaru Desk whether Scott approved a fenced rule change (a2271).


### Fixed

- `.sdlc/bin/sdlc` is sdlc's current bootstrap again: cosign comes from Red Hat's hardened image on registry.access.redhat.com, never ghcr.io (a2130).

## [0.7.0] - 2026-11-24

### Changed

- Gatehouse triage gets `review_result`, so a PR whose review job died before posting anything is held instead of passing.
- Promote signs the image with the fleet cosign key (`sign: true`), because
  bootc hosts are moving to trust only signed `quay.io/crunchtools` images
  (crunchtools/rhel10-bootc-server#47). Needs the repo's `cosign-signing`
  environment to hold `COSIGN_PRIVATE_KEY` and `COSIGN_PASSWORD`.
- The container release runs constitution v1.51.0's `container-release.yml`
  (was v1.46.0) and grants it `issues: write`, so a failed scheduled rebuild
  opens an issue instead of only warning. A `v*` promote now also refuses an
  image whose `version` label names a different release of this repo, so the
  release PR must move the Containerfile's `version` label before its merge is
  tagged; it reads 0.6.2, the current release, so nothing changes today.

## [0.6.2] - 2026-11-10

### Fixed

- **The builder installed `pip install --prefix=/usr .`, which reads only
  pyproject.toml's floor-pins and resolves dependencies fresh at build time**
  instead of installing the committed, Dependabot-maintained `uv.lock`. The
  image shipped whatever had been released that morning, resolved separately
  from the set CI actually tested against (RT #1564; same class of bug that
  caused the mcp-gemini prod outage, PR #72). Added a `lock` stage that
  exports `uv.lock` via `uv export --frozen --no-dev --no-emit-project`, and
  the builder now installs that locked, hashed requirements list with
  `uv pip install --prefix=/usr --no-deps` before installing the project
  itself with `--no-deps` so pip cannot re-resolve around the lock.

## [0.6.1] - 2026-11-09

### Fixed

- **The response ceiling was measured after the chunk was already copied in.**
  The loop appended each chunk and then compared the running total, so exactly
  the response being refused had been copied into the buffer by the time the
  limit looked at it. `aiter_bytes()` promises nothing about chunk size — one
  chunk can be the whole body — so "one chunk over" is not a small overshoot.
  Measured before the copy now, which is the shape the rest of the fleet
  carries (RT #1601, item I20).

  Two tests, as a pair, so the boundary is a claim rather than a coincidence: a
  single chunk one byte over the cap is refused, and a body of exactly the cap
  is accepted.

## [0.6.0] - 2026-11-08

### Fixed

- **A feed behind bot protection was recorded as a feed with no entries.** This
  is the RT #1596 failure in the one server here that reaches arbitrary sites,
  and it was silent. feedparser answers an HTML page — a Cloudflare "Just a
  moment..." challenge among them — with `bozo=False` and zero entries, which is
  indistinguishable from a feed that happens to be empty, and the old guard
  only fired on `bozo and not entries`. A crawl that hit a challenge page
  therefore stored an empty feed and moved on. `fetch_feed` now requires
  feedparser to have recognised a feed format at all (`parsed.version`), and
  says what came back when it did not. A valid feed with no entries is still a
  feed and still succeeds.

- **The response cap is now a ceiling.** It compared `len(response.content)`
  *after* reading the whole body, so the memory the limit exists to protect had
  already been spent by the time it looked. The body is now read in bounded
  pieces and the read aborts the moment the running total passes
  `MAX_RESPONSE_SIZE`; `content-length` is an early reject, guarded so a
  malformed value is not an unhandled `ValueError`.

- **An error says which site answered, and with what.** A definite failure
  reported `HTTP 404` and nothing else, and a transient one logged the same, so
  a dead feed, a parked domain, a login page and a WAF block were one message.
  They now name the method, the URL actually requested after redirects, the
  status, the content-type and a short body snippet.

### Changed

- feedparser is handed the response bytes rather than a decoded string. It
  reads the XML declaration and charset itself, and it is the only thing here
  that knows what a feed claims its encoding is.

- Inherits constitution v1.36.0, whose MCP Server profile 1.8.0 states the
  outbound HTTP contract and checks it. The User-Agent this server already sent
  is what that contract now requires of every server.

## [0.5.1] - 2026-10-31

### Security

- Upgraded locked dependencies within their declared ranges to clear the
  advisories the fleet dependency audit found (anyio, authlib, certifi, cryptography, dnspython, fastmcp, joserfc, opentelemetry-api, pydantic-settings, pygments, pyjwt).

## [0.5.0] - 2026-10-20

### Changed

- Container base images pinned to `quay.io/hummingbird/python:3.14*` instead of
  `latest`, which moved to Python 3.15.0 on 2026-10-20 (crunchtools/constitution#66).

## [0.4.1] - 2026-10-10

### Added
- Tests pin every registered tool into `READ_ONLY` or `WRITES` and fail when a
  tool is in neither, so a new tool has to be classified before it ships
  (crunchtools/constitution#35). The seven annotations from 0.4.0 were
  re-audited against the code and are unchanged.
- A second test calls each read-only tool through the registry with the SQLite
  connection set to `PRAGMA query_only = ON`, and checks that none of them
  starts a feed download. `read_entry` run the same way is refused, which
  shows the guard catches a write.

### Changed
- Inherits constitution v1.22.0; the workflow pins and the pre-commit hook rev
  move with it.
- Constitution is now a v1.18.0 manifest: it holds only what is specific to
  this repo; fleet and profile rules apply by reference.
- Constitution validation is pinned to the inherited release via
  `.github/workflows/constitution.yml`.
- Dependabot auto-merges GitHub Actions minor and patch updates.

## [0.4.0] - 2026-10-02

### Added
- The seven tools that change nothing publish `readOnlyHint: true`:
  `list_feeds`, `get_feed`, `list_entries`, `search_entries`,
  `list_categories`, `export_opml` and `get_stats`. A gateway uses the
  annotation to decide whether an invalid optional argument, such as the
  `feed_id: 0` some clients send as a placeholder, may be dropped or must
  refuse the call (crunchtools/mcp-trentina#335). `read_entry` is not
  annotated, because it marks the entry read.

## [0.3.0] - 2026-09-30

### Added
- `deploy/mcp-feeds-refresh.{service,timer}` — the systemd units that crawl
  feeds, with the README section explaining why a deployment without them is
  broken. Nothing in the server crawls on its own, and a stale cache reports
  as an empty feed rather than as an error: the daily briefing ran for days
  on 61 unfetched feeds with no failure anywhere to notice. The timer fires
  hourly plus once at 05:45, because a consumer that windows on publication
  time permanently loses anything published between the last crawl and its
  own run.
- A fetch that hits a rate limit (429), a gateway 5xx, or a dropped connection
  is retried with exponential backoff, up to three attempts in all. A definite
  answer — 404, 401, 304 — is still acted on at once. Reddit throttles per exit
  IP for a few seconds at a time, which used to cost a feed its whole crawl.

### Changed
- Documented `HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY`, which httpx already
  honoured. They are the answer to a publisher that rate-limits your egress
  IP whatever User-Agent you send.

## [0.2.3] - 2026-09-26

### Changed
- Every ID parameter publishes `minimum: 1` in its tool schema (constitution
  mcp-server 1.5.0), so a gateway such as Trentina can tell `feed_id: 0`
  from a real ID and drop it before forwarding. An optional ID still maps a
  non-positive value to "not given" before the bound applies, so a direct
  `feed_id: 0` is served as before. A required ID of `0` is refused.
- Locked fastmcp moves from 3.1.0 to 4.0.10, the version the image already
  installs, so the tests exercise what ships.

### Fixed
- The image's `version` label said 0.2.1.

## [0.2.2] - 2026-09-26

### Fixed
- `refresh_feeds_tool`: a non-positive `feed_id` means "not given" (refresh
  all) instead of "Feed not found: 0".
- `list_entries_tool`: a non-positive `feed_id` or `category_id` means "not
  given", and a blank `published_after` / `published_before` means no bound.
- Both come from tool-calling models that fill every optional parameter with
  `0` or `""` (RT #1505).
- The fetcher User-Agent carries the package version instead of a stale 0.1.3.

## [0.2.1] - 2026-08-30

### Fixed
- ruff PLR0917 — date-window params (`since_days`, `published_after`,
  `published_before`) are now keyword-only. No behavior change from 0.2.0.

## [0.2.0] - 2026-08-30

### Added
- Optional `since_days`, `published_after`, `published_before` params on
  `list_entries_tool` for date-windowed queries. Filters on
  `datetime(COALESCE(published, created_at))` so null-published entries window by
  ingest time and mixed on-disk timestamp formats normalize correctly.
  Backward-compatible. Spec: `.specify/specs/001-entry-date-window/spec.md`.

## [0.1.3] - 2026-03-08

### Changed
- Wired Pydantic models into the tool runtime path — `FeedInput`, `CategoryInput`,
  `EntryListParams`, and `SearchParams` are now enforced at the top of each tool
  function. Constraints like `extra="forbid"`, `max_length`, and range limits
  (`ge`/`le`) are applied at runtime, not just in tests. Layer 2 (Input
  Validation) moves from 2/3 to 3/3, bringing the constitution scorecard to 23/24
  (Grade A).

### Fixed
- User-Agent version updated from `0.1.0` to `0.1.3`.

## [0.1.2] - 2026-03-08

### Fixed
- MCP Registry name in README for publishing. No functional changes.

## [0.1.1] - 2026-03-08

### Added
- Governance files: SECURITY.md, server.json, .pre-commit-config.yaml, issue
  templates.
- Constitution compliance: SecretStr pattern, all CI gates passing.

### Fixed
- Empty feed titles: when an RSS feed has an empty `<title>` element, fall back to
  the hostname from the feed URL.
- Container build: removed `mkdir /data`, which failed as non-root in the
  Hummingbird base image.
- All 27 Gourmand violations: named constants, match/case, inlined helpers,
  removed verbose comments.

## [0.1.0] - 2026-03-07

Initial tagged release. No GitHub Release was created for this tag, so no
authored release notes exist to back-fill from.
