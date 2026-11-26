# Leaker Usage

> Learn leaker usage including commands, flags, and options

## Access Help

```bash
leaker -h
leaker email -h
man leaker    # installed by Homebrew and the Linux packages
```

## Commands

Leaker uses subcommands to specify the search type:

| Command | Description | Example |
|---------|-------------|---------|
| `email` | Search by email address | `leaker email user@example.com` |
| `username` | Search by username | `leaker username johndoe` |
| `domain` | Search by domain name | `leaker domain example.com` |
| `keyword` | Search by keyword | `leaker keyword "company name"` |
| `phone` | Search by phone number | `leaker phone "+1 (555) 234-1096"` |
| `sources` | List the sources with their key state, search types and limits | `leaker sources` |
| `completion` | Print the shell completion script for bash, zsh or fish | `leaker completion zsh` |

Each search command takes the target as an argument, a list with `-l FILE`, or lines on STDIN.

## Complete Flag Reference

```yaml
Usage: leaker <command> [flags]

  leaker is a leak discovery tool that returns valid credential leaks for emails, using passive online sources.

Flags:
  -h, --help                      Show context-sensitive help.
  -l, --list=FILE                 File with targets, one per line (- reads stdin)
  -s, --sources=online,...        Sources to use for enumeration.
                                  online (default), all, local, or explicit source names.
  --timeout=30s                   Seconds to wait on each request before timing out
  -N, --no-rate-limit             Disable rate limiting (DANGER)
  -t, --threads=10                Targets to search at the same time
  --max-results=1000              Records to fetch per source and target at most
  --max-requests=10               Search requests per source and target at most, to spare API credits
  --all                           Fetch every record up to each API's cap (lifts --max-results, and --max-requests unless given)
  -j, --json                      Output results as JSONL (one JSON object per line)
  --no-deduplication              Disable deduplication of results across sources
  --no-filter                     Disable results filtering, include every result
  -o, --output=FILE               File to write output to
  --overwrite                     Force overwrite of existing output file
  --stats                         Print a table of every source's status after each target
  --stats-file=FILE               Write the per-source table of every target to FILE as JSON
  -p, --provider-config=FILE      Provider config file
  --proxy=STRING                  Proxy URL for every request (default: HTTP_PROXY/HTTPS_PROXY from the environment)
  -A, --user-agent=STRING         Custom user agent
  --insecure                      Disable TLS certificate verification (use with caution)
  --db=FILE                       Path to the local SQLite cache DB
  --no-write-db                   Disable writing results to the local SQLite cache
  --version                       Print version of leaker
  -q, --quiet                     Suppress output, print results only
  -v, --verbose                   Show sources in results output
  -M, --metadata                  Include metadata fields (database) in plain output; JSON always includes them
  -D, --debug                     Enable debug mode
  --no-color                      Disable colored output
  -C, --clear-database            Clear all cached rows from the local SQLite database

Commands:
  domain      Search by domain name.
  email       Search by email address.
  keyword     Search by keyword.
  phone       Search by phone number.
  username    Search by username.
  sources     List the sources with their key state, search types and limits.
  completion  Print the shell completion script.

  Run "leaker <command> --help" for more information on a command.
```

## Flag Categories

### Input

| Flag | Short | Description |
|------|-------|-------------|
| `<command> <target>` | | The search type and one target |
| `--list` | `-l` | File with targets, one per line; `-l -` reads STDIN |
| STDIN | | Lines piped in, e.g. `cat emails.txt \| leaker email`; read only when no target or list is given |

A target argument that names an existing file is read as a list too. Every line is trimmed and lower-cased, and checked against the search type: emails and domains must look like one, and phone numbers keep their digits only and need 10 to 15 of them (`+1 (555) 234-1096` becomes `15552341096`). Lines that do not fit are skipped with a message.

### Source Selection

| Flag | Short | Description |
|------|-------|-------------|
| `--sources` | `-s` | Sources and groups, comma-separated: `online` (default), `all`, `local`, or names such as `dehashed,leakcheck` |

`leaker sources` lists every source. See [Configuration](https://github.com/vflame6/leaker/wiki/Configuration#source-groups) for the groups.

### Limits

| Flag | Short | Description |
|------|-------|-------------|
| `--max-results` | | Records to fetch per source and target at most (default 1000) |
| `--max-requests` | | Search requests (pages) per source and target at most (default 10), a guard for API credits. Intelligence X counts file reads |
| `--all` | | Fetch everything each API serves: lifts `--max-results`, and `--max-requests` unless you give it too |
| `--threads` | `-t` | Targets in progress at once (default 10) |

Retries of busy APIs do not count against `--max-requests`. Without a request limit (`--all`), a search still stops after 1000 requests, or when an API keeps repeating a page or sending empty pages.

When a source leaves records behind, leaker prints a notice saying how many were fetched and how to get the rest:

```
[WARN] dehashed: 1000 of 4213 fetched; raise --max-results or use --all
[WARN] hibr: 60 fetched; raise --max-requests or use --all
[WARN] intelx: 14 fetched from 10 of 57 files; raise --max-requests (default 10 for intelx) or use --all
[WARN] proxynova: 100 of 523 fetched; the API returns at most 100 per search
```

### Output

| Flag | Short | Description |
|------|-------|-------------|
| `--output` | `-o` | Also write results to a file (private to you; never replaces an existing file) |
| `--overwrite` | | Replace an existing output or stats file |
| `--json` | `-j` | Output in JSONL format (one JSON object per line) |
| `--verbose` | `-v` | Include the source name in each result line |
| `--metadata` | `-M` | Include the breached database name in plain output |
| `--quiet` | `-q` | Print results only: no banner, messages or summary tables |
| `--stats` | | Print every target's summary table |
| `--stats-file` | | Save every target's summary table as JSON |
| `--no-color` | | Disable colored output |

### Filtering & Deduplication

| Flag | Description |
|------|-------------|
| `--no-filter` | Keep every result, also those that do not match the target |
| `--no-deduplication` | Keep identical results from different sources |

### Network

| Flag | Short | Description |
|------|-------|-------------|
| `--proxy` | | Proxy URL for every request: `http://`, `https://`, `socks5://` or `socks5h://`. Without it, `HTTPS_PROXY`, `HTTP_PROXY` and `NO_PROXY` apply |
| `--user-agent` | `-A` | Custom User-Agent header for all requests |
| `--insecure` | | Skip TLS certificate verification |
| `--timeout` | | Time to wait for each request (default 30s) |
| `--no-rate-limit` | `-N` | Disable the per-source rate limits (**use with caution**) |

Requests answered with 429, 502, 503 or 504 are retried up to three times with backoff, waiting what `Retry-After` asks for up to 30 seconds. 401, 402 and 403 are never retried. Redirects are never followed, so an API key never reaches another host.

### Local Database

| Flag | Short | Description |
|------|-------|-------------|
| `--db` | | Path of the local SQLite database |
| `--no-write-db` | | Do not save results to the local database |
| `--clear-database` | `-C` | Delete every row of the local database (asks for confirmation) |

### Configuration

| Flag | Short | Description |
|------|-------|-------------|
| `--provider-config` | `-p` | Path to the provider config file |

### Debug

| Flag | Short | Description |
|------|-------|-------------|
| `--debug` | `-D` | Enable debug-level logging (requests are logged with keys redacted) |
| `--version` | | Print version and exit |

## Summary Table

With `--stats`, leaker prints a table to STDERR after each target (not with `-q`):

```
SOURCE      STATUS     FETCHED       KEPT  REQUESTS  CREDITS  TIME
dehashed    truncated  1000 of 4213  987   1         95 left  1.8s
intelx      ok         6             6     8         -        9.4s
proxynova   ok         3 of 3        1     1         -        820ms
snusbase    no key     -             -     -         -        -
whiteintel  auth       0             0     1         -        410ms
```

| Column | Meaning |
|--------|---------|
| `FETCHED` | Records the source returned, and the total when the API says how many exist |
| `KEPT` | Records left after filtering and deduplication |
| `REQUESTS` | HTTP requests sent, retries included |
| `CREDITS` | What the API reports: credits, quota or calls left, or points used |
| `TIME` | Time the source spent on the target |

| Status | Meaning |
|--------|---------|
| `ok` | Searched; everything the API returned was fetched |
| `cached` | The local database answered (source `local`) |
| `truncated` | Records were left behind; a notice says how to get them |
| `no key` | Skipped: no API key configured |
| `unsupported` | Skipped: the source cannot search this type |
| `auth` | The API refused the key |
| `quota` | The key has no credits or requests left |
| `rate-limited` | The API kept answering 429 after the retries |
| `error` | Anything else; the error is printed above the table |

A target that every source failed to search is reported as an error, never as "Found 0 leaks".

## Stats File

`--stats-file run.json` saves the tables of all targets as one JSON document (private to you), written even when the run is interrupted:

```json
{
  "version": "v1.9.1",
  "type": "email",
  "started": "2026-11-26T12:00:00Z",
  "time_ms": 2310,
  "targets": [
    {
      "target": "user@example.com",
      "found": 4,
      "time_ms": 2290,
      "sources": [
        {"source": "dehashed", "status": "ok", "fetched": 3, "total": 3, "kept": 3, "requests": 1, "credits_left": 95, "time_ms": 1810},
        {"source": "proxynova", "status": "ok", "fetched": 2, "total": 2, "kept": 1, "requests": 1, "time_ms": 820},
        {"source": "snusbase", "status": "no key", "fetched": 0, "kept": 0, "requests": 0, "time_ms": 0}
      ]
    }
  ]
}
```

Source rows can also carry `credits_used`, `truncated` and `error`; `total` is left out when the API does not report one.

## Interrupting a Run

Press Ctrl-C once to stop: no new target starts, the results already found are written, leaker prints `Interrupted` and exits with code 130. Press it again to exit at once.

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | The run finished, with or without leaks |
| `1` | A runtime error, for example every source failed for a target |
| `2` | A usage or configuration problem (unknown flag or source, missing key, existing output file, ...); nothing was searched |
| `130` | Interrupted |
