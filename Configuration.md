# Configuration

> Set up API keys and configure leaker for maximum coverage

## Provider Config File

Leaker reads API keys from a YAML file. The default location is in your user config directory:

- **Linux:** `$HOME/.config/leaker/provider-config.yaml` (or `$XDG_CONFIG_HOME/leaker/`)
- **macOS:** `$HOME/Library/Application Support/leaker/provider-config.yaml`
- **Windows:** `%AppData%\leaker\provider-config.yaml`
- **Custom path:** the `-p` flag or the `LEAKER_PROVIDER_CONFIG` environment variable

The first search creates the file with an empty list for every source that takes a key. It holds secrets, so leaker creates it readable by you only (mode 0600, directory 0700) and tightens it, with a warning, if other users can read it. A file given with `-p` must exist.

## Example Provider Config

```yaml
breachdirectory: [YOUR_RAPIDAPI_KEY]
breachhouse: [YOUR_BREACH_HOUSE_TOKEN]
dehashed: [YOUR_DEHASHED_API_KEY]
flare: [YOUR_FLARE_API_KEY]
hibr: [YOUR_HIBR_API_KEY]
hudsonrock: [YOUR_CAVALIER_API_KEY]
intelx: [free.intelx.io:YOUR_INTELX_UUID]
leakcheck: [YOUR_LEAKCHECK_API_KEY]
leaklookup: [YOUR_LEAKLOOKUP_API_KEY]
leakradar: [YOUR_LEAKRADAR_API_KEY]
leaksight: [YOUR_LEAKSIGHT_TOKEN]
osintleak: [YOUR_OSINTLEAK_API_KEY]
snusbase: [YOUR_SNUSBASE_ACTIVATION_CODE]
spycloud: [YOUR_SPYCLOUD_API_KEY]
weleakinfo: [YOUR_PUBLIC_KEY:YOUR_PRIVATE_KEY]
whiteintel: [YOUR_WHITEINTEL_API_KEY]
```

Sources without a key are skipped. A source you name with `-s` but have no key for stops the run before anything is sent (exit code 2), so a search that cannot run never reports "0 leaks".

## Multi-Key Load Balancing

Each source accepts a list of API keys. Leaker picks one of them for every request:

```yaml
leakcheck: [key1, key2, key3]
dehashed: [key_a, key_b]
```

This is useful for:
- Spreading API quota across multiple accounts
- Avoiding rate limits on high-volume scans
- Redundancy if one key expires

## Sources and Keys

### Sources Without API Keys

| Source | Notes |
|--------|-------|
| [ProxyNova](https://www.proxynova.com/tools/comb) | Free, no key; serves the first 100 results of a search |
| [Hudson Rock](https://hudsonrock.com/) | Free endpoints without a key; the paid Cavalier API with one |

### Sources Requiring API Keys

| Source | Key Format | How to Get |
|--------|-----------|------------|
| [BreachDirectory](https://breachdirectory.org/) | RapidAPI key | Sign up on [RapidAPI](https://rapidapi.com/) and subscribe to the BreachDirectory API |
| [Breach House](https://breach.house/) | API token | Paid plan at breach.house |
| [DeHashed](https://dehashed.com/) | API key | Paid subscription at dehashed.com |
| [Flare](https://flare.io/) | API key | Flare plan with the Account & Session Takeover Prevention (ASTP) licence |
| [Have I Been Ransomed?](https://haveibeenransom.com/) | API key | Paid plan at haveibeenransom.com |
| [Hudson Rock](https://hudsonrock.com/) | Cavalier API key (optional) | Paid Cavalier API subscription |
| [Intelligence X](https://intelx.io/) | `HOST:API_KEY` | Free tier available at intelx.io |
| [LeakCheck](https://leakcheck.io/?ref=486555) | API key | Paid subscription at leakcheck.io |
| [LeakRadar](https://leakradar.io/) | API key | Paid subscription at leakradar.io |
| [Leak-Lookup](https://leak-lookup.com/) | API key | A private key returns full records; a public key returns breach names only |
| [LeakSight](https://leaksight.com/) | Token | Paid subscription at leaksight.com |
| [OSINTLeak](https://app.osintleak.com/auth/signup?referral_code=FLAME6) | API key | Paid subscription at osintleak.com |
| [Snusbase](https://snusbase.com/) | Activation code | Paid subscription at snusbase.com |
| [SpyCloud](https://spycloud.com/) | API key | SpyCloud Investigations licence; the key works from allow-listed IP addresses |
| [WeLeakInfo](https://weleakinfo.io/) | `PUBLIC_KEY:PRIVATE_KEY` | Paid subscription at weleakinfo.io |
| [WhiteIntel](https://whiteintel.io/) | API key | Paid subscription at whiteintel.io |

> **SpyCloud and Flare** were built from the vendors' API documentation and have not yet been confirmed against a live key. If you have a licence, a report of what works (or a recorded response with the keys removed) is very welcome.

### Intelligence X Tiers

Intelligence X uses a `HOST:API_KEY` format. The host depends on your subscription tier:

```yaml
# Free tier
intelx: [free.intelx.io:your-uuid-here]

# Paid tier
intelx: [2.intelx.io:your-uuid-here]
```

Keys without a host are ignored, with a warning.

### WeLeakInfo Composite Key

WeLeakInfo requires both a public and a private key separated by a colon:

```yaml
weleakinfo: [your_public_key:your_private_key]
```

## Source Search Type Support

Each source declares the search types its API really supports. For any other type, a group (`-s online`, the default) skips the source and shows it as `unsupported` in the summary table; naming it with `-s` is an error that lists the types it can search (exit code 2). Leaker never sends a search to another field, such as a phone number as a username.

| Source | Email | Username | Domain | Keyword | Phone |
|--------|:-----:|:--------:|:------:|:-------:|:-----:|
| BreachDirectory (auto-detects the target) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Breach House | - | - | ✅ | - | - |
| DeHashed | ✅ | ✅ | ✅ | ✅ | ✅ |
| Flare | ✅ | - | ✅ | - | - |
| Have I Been Ransomed? | - | - | ✅ | - | - |
| Hudson Rock | ✅ | ✅ | ✅ | - | - |
| Intelligence X (free text) | ✅ | ✅ | ✅ | ✅ | ✅ |
| LeakCheck | ✅ | ✅ | ✅ | ✅ | ✅ |
| LeakRadar | ✅ | ✅ | ✅ | - | - |
| Leak-Lookup | ✅ | ✅ | ✅ | - | ✅ |
| LeakSight | ✅ | ✅ | ✅ | - | ✅ |
| OSINTLeak | ✅ | ✅ | ✅ | - | ✅ |
| ProxyNova (free text) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Snusbase | ✅ | ✅ | ✅ | - | - |
| SpyCloud | ✅ | ✅ | ✅ | - | ✅ |
| WeLeakInfo | ✅ | ✅ | ✅ | - | - |
| WhiteIntel | ✅ | ✅ | ✅ | - | - |
| local (database) | ✅ | ✅ | ✅ | ✅ | ✅ |

Breach House and Have I Been Ransomed? return listing metadata only (title, website, group, country, date), never leaked records.

## Limits and Rate Limits

Every source waits at least its interval between two of its requests (pages and retries included); `--no-rate-limit` turns this off. Paged sources ask for as many records per page as needed, up to the page size; the cap is the most one search can return.

| Source | Interval | Page size | Cap | Notes |
|--------|---------:|----------:|----:|-------|
| BreachDirectory | 1s | - | - | One answer |
| Breach House | 1s | 200 | 200 | Per category (ransomware, breaches, leads, stealers) |
| DeHashed | 100ms | 10000 | 10000 | Shows the credits left |
| Flare | 1s | 10000 | - | Cursor paging |
| Have I Been Ransomed? | 1s | - | - | Every page counts against the key's quota |
| Hudson Rock | 100ms | - | - | One answer |
| Intelligence X | 1s | 100 | 1000 | Every file read counts as a request (10 per target by default); free keys get up to 200 records |
| LeakCheck | 333ms | 1000 | - | Offsets up to 2,500, so up to 3,000 records; shows the quota left |
| LeakRadar | 200ms | 100 | - | 1000 per page for domains; shows the auto-unlock points used |
| Leak-Lookup | 1s | - | - | One answer |
| LeakSight | 500ms | - | - | One answer |
| OSINTLeak | 500ms | 100 | - | |
| ProxyNova | 667ms | 100 | 100 | About 90 requests per minute |
| Snusbase | 500ms | - | - | Plus combo, hash and IP lookups |
| SpyCloud | 1s | 1000 | - | Cursor paging |
| WeLeakInfo | 200ms | 1000 | 1000 | One answer |
| WhiteIntel | 5s | 5000 | - | "Please wait 5 seconds between requests"; shows the calls left today |

`leaker sources` prints the interval, page size and cap of every source. See [Usage](https://github.com/vflame6/leaker/wiki/Usage#limits) for `--max-results`, `--max-requests` and `--all`.

## Source Groups

`-s` takes source names and groups, comma-separated:

| Token | Meaning |
|-------|---------|
| `online` | Every online source with what it needs (default) |
| `local` | Only the local database |
| `all` | Every online source and the local database |
| `<name>,...` | The sources named, e.g. `-s dehashed,leakcheck` |

Groups skip sources without a key or without the search type and say so once: `4 of 17 sources active; 13 skipped (no key)`.

## Local Database

Every result leaker shows is saved to a local SQLite database, so it can be searched again later without spending API credits:

- **Location:** `leaker.db` next to the provider config, or `--db FILE`, or `LEAKER_DB`
- **Search it:** `-s local` (only the database) or `-s all` (online sources too); its rows show as the `local` source with the status `cached`
- **Do not write:** `--no-write-db` or `LEAKER_NO_WRITE_DB=true`
- **Clear it:** `leaker -C` (asks for confirmation)

The database files are private to you (mode 0600).

## Environment Variables

| Variable | Description |
|----------|-------------|
| `LEAKER_PROVIDER_CONFIG` | Path of the provider config file (`-p` wins) |
| `LEAKER_DB` | Path of the local database (`--db` wins) |
| `LEAKER_NO_WRITE_DB` | `true` or `1` to stop writing to the local database |
| `HTTPS_PROXY`, `HTTP_PROXY`, `NO_PROXY` | Proxy for every request when `--proxy` is not given |

## Verifying Configuration

After adding your keys, check which sources are ready:

```bash
leaker sources
```

The `KEY` column shows `configured`, `missing`, `optional` (works without a key) or `not needed`. A test search with `--stats` shows each source's status, for example `auth` when its key is refused, and `-v` shows which source each result came from:

```bash
leaker email test@example.com --stats -v
```

## Adding New Sources

Leaker has a modular source architecture. Each source is one file in `runner/sources/` implementing the `Source` interface:

```go
type Source interface {
    // Search runs one search and calls emit for every record found.
    // Errors are returned; the runner owns the goroutines.
    Search(ctx context.Context, q Query, s *Session, emit func(Result)) (Stats, error)
    Name() string
    UsesKey() bool
    NeedsKey() bool
    AddApiKeys([]string)
    HasKeys() bool
    MinInterval() time.Duration // minimum time between two requests
    Types() []ScanType          // only the types the API really searches
    Limits() Limits             // page size and cap of one search
}
```

- Send every request with `session.Do(ctx, req)`: it applies the rate limit, retries, turns error statuses into typed errors and keeps keys out of messages.
- Paged APIs use the shared pager (`runner/sources/paging.go`), which applies `--max-results` and `--max-requests` and reports truncation.
- Register the source in `NewSources()` in `runner/sources.go`, and add it to the table tests in `runner/sources/sources_test.go` with fixtures in `runner/sources/testdata/<source>/`.

Contributions are welcome - open a PR on [GitHub](https://github.com/vflame6/leaker).
