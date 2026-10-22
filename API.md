RuleRadar serves a **read-only JSON API** for querying the detection rules it tracks and their change history from scripts, pipelines and other tools.

- [Getting a key](#getting-a-key)
- [Authentication](#authentication)
- [Conventions](#conventions) — base URL, pagination, timestamps, `since`, errors, rate limits
- [Endpoints](#endpoints)
  - [`GET /me`](#get-me)
  - [`GET /status`](#get-status)
  - [`GET /repos`](#get-repos)
  - [`GET /detections`](#get-detections)
  - [`GET /detections/{source}/{file_path}`](#get-detectionssourcefile_path)
  - [`GET /history/{source}/{file_path}`](#get-historysourcefile_path)
  - [`GET /updates`](#get-updates)
  - [`GET /my-rules`](#get-my-rules)
- [Object reference](#object-reference)
- [Examples](#examples)
- [Security notes](#security-notes)

---

## Getting a key

1. Log in to RuleRadar and open **Settings → API Key**.
2. Choose how long the key should last under **Expires after**: 1 day, 7 days, 30 days (the default), 90 days, 1 year or Never.
3. Click **Generate API Key**.
4. Copy the key immediately. **It is shown only once.** RuleRadar stores only a hash of it and can't show it again.

Each user can have **one** key, and it has the same access as that user's account.

### Managing your key

| Action | What happens |
|---|---|
| **Regenerate Key** | Revokes your current key and issues a new one in a single step, with the expiration you pick. The old key stops working immediately; the new one is shown once. Use it if you lose the key, it expires, or you want to rotate it. |
| **Revoke Key** | Deletes your key. It stops working on the very next request. You can generate a new one at any time. |

Admins can revoke any user's key from **Admin → Users**, which also shows whether each key is active or expired. Deleting a user deletes their key.

Settings shows the start of your key (for example `rr_AbC12345…`), when it was created, when it expires, and when and from which IP it was last used. Last-used is updated at most once a minute.

### Expiration

- An expired key is rejected with `401` and the message `API key has expired. Regenerate it on the Settings page.` It stays listed on Settings as **Expired** until you regenerate or revoke it.
- Expiry is checked on every request, to the second.
- `GET /me` returns `key_expires_at`, so a script can warn before its key runs out.
- **Never** keys stay valid until revoked. Prefer an expiration unless something long-running depends on the key, and rotate never-expiring keys yourself.

## Authentication

Send the key as a Bearer token in the `Authorization` header on every request:

```
Authorization: Bearer rr_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

- This header is the **only** way to authenticate. Keys in the URL (`?api_key=`), other headers (`X-API-Key`), and browser login sessions are all rejected.
- Keys start with `rr_`. Secret scanners can match that prefix if a key ends up somewhere it shouldn't.
- A missing, invalid, revoked or expired key gets `401 Unauthorized` with a `WWW-Authenticate: Bearer realm="RuleRadar"` header. For an expired key, the message says so.

Store the key the way you would a password: in an environment variable or a secret manager, not in source code.

```bash
export RULERADAR_API_KEY=rr_xxxxxxxx...
curl -H "Authorization: Bearer $RULERADAR_API_KEY" http://localhost:5000/api/v1/me
```

## Conventions

### Base URL

```
http(s)://<your-ruleradar-host>:<port>/api/v1
```

For example `http://localhost:5000/api/v1`. Settings → API Key shows the exact base URL of your instance.

### Methods and responses

- Every endpoint is `GET`. Other methods return `405`.
- Responses are JSON (`Content-Type: application/json`) and are sent with `Cache-Control: no-store`.
- The API sends no CORS headers, so browsers won't let other websites read it.

### Pagination

List endpoints (`/detections`, `/updates`) accept:

| Parameter | Default | Range |
|---|---|---|
| `page` | `1` | 1 – 1,000,000 |
| `per_page` | `50` | 1 – 200 |

and wrap results like this:

```json
{
  "data": [ ... ],
  "pagination": { "page": 1, "per_page": 50, "total": 1234, "total_pages": 25 }
}
```

Keep requesting the next `page` until `page` equals `total_pages`. `total_pages` is at least `1`, even when `total` is `0`.

### Timestamps

All timestamps are UTC, in ISO 8601 format with a `Z` suffix: `2026-10-18T17:42:31Z`.

### Time filters: `days` and `since`

- `days=N` keeps only results from the last N days (a positive integer).
- `since=<ISO 8601>` keeps only results at or after a moment in time. It accepts:
  - a date: `2026-10-01` (midnight UTC)
  - a datetime: `2026-10-01T12:00:00Z`, or `2026-10-01T08:00:00-04:00` with an offset
  - a datetime with no offset, which is treated as UTC

  When writing the value into a URL, encode `+` in an offset as `%2B`.
- If you send both, the stricter of the two applies.

### Booleans

`true`, `1` and `yes` (any case) mean true. Anything else, or leaving the parameter out, means false.

### Text search

`q`, `description`, `mitre` and `details` are case-insensitive substring matches. `source` and `change_type` must match exactly.

### Errors

Every error has the same shape:

```json
{ "error": { "status": 400, "message": "'per_page' must be between 1 and 200." } }
```

| Status | Meaning |
|---|---|
| `400` | A query parameter is invalid. The message says which one and why. |
| `401` | The key is missing, invalid, revoked or expired. |
| `404` | The endpoint or rule doesn't exist. |
| `405` | The method isn't `GET`. |
| `429` | Rate limited. Wait for the number of seconds in the `Retry-After` header. |

### Rate limits

| Limit | Applies to |
|---|---|
| 120 requests per minute | each key |
| 10 failed authentications per minute | each client IP |

Failed attempts from an IP never block valid keys, so other users behind the same router or proxy keep working.

The limits are kept in memory and reset when RuleRadar restarts.

---

## Endpoints

### `GET /me`

Returns who the key belongs to and when the key expires. Use it to check that a key works.

```json
{
  "username": "alice",
  "is_admin": false,
  "key_prefix": "rr_AbC12345",
  "key_created_at": "2026-10-18T17:19:09Z",
  "key_expires_at": "2026-11-17T17:19:09Z"
}
```

`key_expires_at` is `null` for a key that never expires.

### `GET /status`

Returns scan status.

```json
{
  "is_scanning": false,
  "last_scan": "2026-10-18T16:00:41Z",
  "last_scan_new": 3,
  "last_scan_modified": 12,
  "next_scan": "2026-10-18T18:00:00Z",
  "repos": [
    { "name": "sigma", "status": "ready", "error": "", "last_synced_at": "2026-10-18T16:00:12Z" }
  ]
}
```

| Field | Meaning |
|---|---|
| `last_scan_new`, `last_scan_modified` | Rules added and modified by the most recent scan. |
| `next_scan` | The next scheduled scan. Scans run at every even UTC hour. |
| `repos[].status` | `pending`, `cloning`, `indexing`, `ready`, `error` or `inactive`. |

### `GET /repos`

Returns the monitored repositories. Local disk paths are never included.

```json
{
  "data": [
    {
      "name": "sigma",
      "display_name": "SigmaHQ / sigma",
      "url": "https://github.com/SigmaHQ/sigma",
      "branch": "master",
      "parser": "sigma",
      "enabled": true,
      "status": "ready",
      "last_sha": "4f9c1e0…",
      "last_synced_at": "2026-10-18T16:00:12Z"
    }
  ]
}
```

`name` is the value to use as `source` in other endpoints. The built-in sources are `sigma`, `splunk`, `elastic`, `panther`, `sublime` and `anvilogic`; custom repos use the name an admin gave them.

### `GET /detections`

Searches the current rules. Results are sorted by most recently updated first and paginated.

| Parameter | Matches |
|---|---|
| `q` | Title contains this text |
| `description` | Description contains this text |
| `source` | Exact source name, e.g. `sigma` (see [`/repos`](#get-repos)) |
| `mitre` | A MITRE ATT&CK technique ID. Matches as a substring, so `T1059` also finds its sub-techniques such as `T1059.001`. RuleRadar tracks techniques only, not tactics. |
| `details` | Text anywhere in the detection logic, SPL, author, status, date, references or the raw rule file |
| `days` | Updated in the last N days |
| `since` | Updated at or after this time (see [`since`](#time-filters-days-and-since)) |
| `my_rules` | `true` keeps only rules in your My Rules list. An empty list returns nothing. |
| `include_raw` | `true` adds each rule's full file as `raw_content` |
| `page`, `per_page` | [Pagination](#pagination) |

All filters combine with AND.

```bash
curl -H "Authorization: Bearer $RULERADAR_API_KEY" \
  "http://localhost:5000/api/v1/detections?source=sigma&mitre=T1059&days=30&per_page=100"
```

Each item in `data` is a [Detection](#detection).

### `GET /detections/{source}/{file_path}`

Returns one rule: a [Detection](#detection), always with `raw_content`, plus `modification_count` (how many times it has been recorded as modified).

`file_path` is the rule's path inside its repo, exactly as other endpoints return it. Slashes stay as they are:

```bash
curl -H "Authorization: Bearer $RULERADAR_API_KEY" \
  "http://localhost:5000/api/v1/detections/sigma/rules/windows/process_creation/proc_creation_win_powershell_download_cradle.yml"
```

Returns `404` if there's no such rule. A deleted rule also returns `404` here; use [`/history`](#get-historysourcefile_path) for those.

### `GET /history/{source}/{file_path}`

Returns every recorded change event for one rule, newest first, each with its diff. It also works for deleted rules, as long as their events are still kept.

```json
{
  "source": "sigma",
  "file_path": "rules/windows/…/proc_creation_win_example.yml",
  "data": [
    {
      "id": 48211,
      "source": "sigma",
      "change_type": "modified",
      "title": "Example Rule",
      "detected_at": "2026-10-18T16:00:30Z",
      "url": "https://github.com/SigmaHQ/sigma/blob/master/rules/…",
      "file_path": "rules/windows/…/proc_creation_win_example.yml",
      "lines_added": 2,
      "lines_removed": 1,
      "diff": "--- a/rules/…\n+++ b/rules/…\n@@ …"
    }
  ]
}
```

Each item is an [Event](#event) with `diff` included.

RuleRadar keeps a limited number of events per rule, chosen at setup (50, 100, 1,000 or 10,000) and shown in Admin → Application Settings. Older events are deleted after each scan.

Returns `404` if the rule has neither a current entry nor any recorded history.

### `GET /updates`

The change feed: rules that were added, modified, renamed or deleted, plus new releases of the monitored repos. Newest first, paginated.

| Parameter | Matches |
|---|---|
| `source` | Exact source name |
| `change_type` | `new`, `modified`, `deleted`, `renamed` or `release`. Leave it out for all types. |
| `q` | Title contains this text (for releases, the release name) |
| `details` | Text in the diff, the rule's author, status, date, description, references or raw file, or a release's notes |
| `days` | Detected in the last N days |
| `since` | Detected at or after this time |
| `my_rules` | `true` keeps only events for rules in your My Rules list. Releases are excluded. An empty list returns nothing. |
| `include_diff` | `true` adds the unified `diff` to each rule event |
| `page`, `per_page` | [Pagination](#pagination) |

```bash
# Everything that changed since a given time, with diffs
curl -H "Authorization: Bearer $RULERADAR_API_KEY" \
  "http://localhost:5000/api/v1/updates?since=2026-10-18T00:00:00Z&include_diff=true&per_page=200"
```

Each item in `data` is an [Event](#event) or a [Release event](#release-event). Check `change_type` to tell them apart.

### `GET /my-rules`

Returns your My Rules list: the filter entries (rules added from Detections, Updates or a CSV upload) and the rules they currently match, up to 500.

```json
{
  "filters": [
    { "rule_id": "5f1a…", "title_pattern": "", "source": "sigma" },
    { "rule_id": "", "title_pattern": "lsass", "source": "" }
  ],
  "data": [ { "source": "sigma", "title": "…", "...": "..." } ]
}
```

A rule matches if it matches **any** filter entry. Within an entry, every non-empty field must match. Each item in `data` is a [Detection](#detection) without `raw_content`.

---

## Object reference

### Detection

| Field | Type | Notes |
|---|---|---|
| `source` | string | Repo name, e.g. `sigma` |
| `file_path` | string | Path inside the repo |
| `rule_id` | string | The rule's own ID (Sigma `id`, Panther `RuleID`, …); may be empty |
| `title` | string | |
| `description` | string | |
| `author` | string | May be empty |
| `status` | string | The rule's own status (e.g. `stable`, `experimental`); may be empty |
| `date` | string | The rule's own date field, as written in the file; may be empty |
| `mitre_techniques` | string[] | MITRE ATT&CK technique IDs found anywhere in the rule file, e.g. `["T1059", "T1059.001"]`. Empty if the rule references none. Sublime rules use their own categories rather than ATT&CK IDs, so they rarely have any. |
| `references` | string[] | URLs |
| `detection_logic` | string | Sigma `detection:` block, Elastic query, prefixed with its language: `[EQL]`, `[KUERY]` (KQL), `[ESQL]` or `[LUCENE]`, or no prefix when the rule has no query language (e.g. machine-learning rules), Sublime MQL, Anvilogic non-Splunk logic. Empty for Splunk and Panther. |
| `spl` | string | Splunk SPL (Splunk, and Anvilogic Splunk rules). Otherwise empty. |
| `rule_url` | string | The file on GitHub |
| `first_seen` | timestamp | When RuleRadar first indexed the rule |
| `last_updated` | timestamp | When RuleRadar last saw it change |
| `raw_content` | string | The full rule file. Only with `include_raw=true`, and always on the single-rule endpoint. |
| `modification_count` | integer | Single-rule endpoint only |

### Event

| Field | Type | Notes |
|---|---|---|
| `id` | integer | |
| `source` | string | |
| `change_type` | string | `new`, `modified`, `renamed` or `deleted` |
| `title` | string | Rule title at the time of the event |
| `detected_at` | timestamp | When the scan recorded it |
| `url` | string | The file on GitHub |
| `file_path` | string | |
| `rule_id` | string | `/updates` only. Empty once the rule is deleted. |
| `mitre_techniques` | string[] | `/updates` only. Empty once the rule is deleted. |
| `lines_added`, `lines_removed` | integer | Size of the diff. `0` for `new` events. |
| `diff` | string | Unified diff. `/history` always; `/updates` only with `include_diff=true`. Empty for `new` events. |

### Release event

Appears in `/updates` when a monitored repo publishes a GitHub release.

| Field | Type | Notes |
|---|---|---|
| `id` | integer | |
| `source` | string | |
| `change_type` | string | Always `release` |
| `title` | string | Release name |
| `tag_name` | string | e.g. `r2026-10-01` |
| `body` | string | Release notes (Markdown) |
| `detected_at` | timestamp | |
| `url` | string | The release page on GitHub |

---

## Examples

### Check a key

```bash
curl -s -H "Authorization: Bearer $RULERADAR_API_KEY" http://localhost:5000/api/v1/me
```

### Warn when the key expires within 7 days

```bash
EXP=$(curl -s -H "Authorization: Bearer $RULERADAR_API_KEY" http://localhost:5000/api/v1/me | jq -r '.key_expires_at // empty')
if [ -n "$EXP" ] && [ "$(date -u -d "$EXP" +%s)" -lt "$(date -u -d '+7 days' +%s)" ]; then
  echo "RuleRadar API key expires $EXP — regenerate it on Settings" >&2
fi
```

### Titles of rules modified in the last day

```bash
curl -s -H "Authorization: Bearer $RULERADAR_API_KEY" \
  "http://localhost:5000/api/v1/updates?change_type=modified&days=1&per_page=200" \
  | jq -r '.data[] | "\(.source)\t\(.title)"'
```

### Did anything in My Rules change since yesterday?

```bash
SINCE=$(date -u -d yesterday +%Y-%m-%dT%H:%M:%SZ)
curl -s -H "Authorization: Bearer $RULERADAR_API_KEY" \
  "http://localhost:5000/api/v1/updates?my_rules=true&since=$SINCE" \
  | jq '.pagination.total'
```

### Download every Sigma rule for a technique (Python, all pages)

```python
import os, requests

BASE = "http://localhost:5000/api/v1"
HEADERS = {"Authorization": f"Bearer {os.environ['RULERADAR_API_KEY']}"}

def get_all(path, **params):
    page = 1
    while True:
        r = requests.get(f"{BASE}{path}", headers=HEADERS,
                         params={**params, "page": page, "per_page": 200}, timeout=30)
        r.raise_for_status()
        body = r.json()
        yield from body["data"]
        if page >= body["pagination"]["total_pages"]:
            break
        page += 1

for rule in get_all("/detections", source="sigma", mitre="T1003", include_raw="true"):
    print(rule["file_path"])
```

To stay under the rate limit, keep to roughly 2 requests per second. If you do get a `429`, wait for the number of seconds in `Retry-After` and try again.

### A rule's full history

```bash
curl -s -H "Authorization: Bearer $RULERADAR_API_KEY" \
  "http://localhost:5000/api/v1/history/sigma/rules/windows/process_creation/proc_creation_win_example.yml" \
  | jq -r '.data[] | "\(.detected_at)  \(.change_type)  +\(.lines_added) -\(.lines_removed)"'
```

---

## Security notes

- **Storage.** A key is `rr_` plus 256 random bits. RuleRadar stores only its SHA-256 hash, so a copy of the database doesn't reveal any keys. A lost key can't be recovered, only regenerated or revoked.
- **Transport.** RuleRadar serves plain HTTP by default. Anyone who can watch the network between your client and the server can read a key sent over it. If keys will cross a network you don't trust, put RuleRadar behind an HTTPS reverse proxy and set `RULERADAR_SITE_URL` to its `https://` address.
- **Lifetime.** Give keys an expiration and regenerate them periodically. Regenerating revokes the old key in the same step, so there's never a window where two keys work.
- **Access.** A key has the same access as its user. The API is read-only and has no admin-only endpoints.
- **Auditing.** Generating, regenerating and revoking keys (with the chosen expiration), uses of expired keys, and failed API authentications are recorded in **Admin → Activity Log**.
