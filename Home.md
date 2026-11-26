# Leaker Overview

> A passive leak enumeration tool for discovering credential exposures

## What is Leaker?

Leaker is a credential leak discovery tool that aggregates results from multiple breach databases and leak sources. Using passive online queries, it searches for exposed credentials by email, username, domain, keyword, or phone number.

It only does passive queries - no direct interaction with targets. All requests go through source APIs, respecting their terms and rate limits. Useful for penetration testers and red teamers during OSINT phases.

Created by Maksim Radaev/[@vflame6](https://github.com/vflame6).

## Features

- **17 passive sources** - aggregates results from multiple breach databases for broad coverage, plus a local cache of everything found before
- **5 search types** - email, username, domain, keyword and phone number; each source runs only the types its API can search
- **Per-source summary** - with `--stats`, a table after each target shows every source's status (`ok`, `truncated`, `no key`, `auth`, `quota`, ...), records fetched and kept, requests, credits and time; `--stats-file` saves it as JSON
- **Pagination with a credit guard** - up to `--max-results` records (default 1000) in up to `--max-requests` requests (default 10; IntelX counts file reads) per source and target, or everything with `--all`; a notice says when results were left behind and how to get them
- **Parallel targets** - every source works through the target list at its own pace, up to `-t` targets at a time (default 10)
- **Reliable requests** - 429, 502, 503 and 504 are retried with backoff (honouring `Retry-After`), connections are reused, and redirects are never followed, so API keys never reach another host
- **Automatic deduplication** - removes duplicate results across sources
- **Multiple output formats** - plain text and JSONL for pipeline integration
- **Built-in rate limiting** - every source waits its own interval between requests
- **Proxy support** - route all traffic through an HTTP(S) or SOCKS5 proxy, or use `HTTPS_PROXY` from the environment
- **Multi-key load balancing** - distribute requests across multiple API keys per source
- **STDIN/STDOUT and lists** - pipe targets in, read them from a file, pipe results out
- **Easy to install** - Homebrew, Docker, .deb/.rpm/.apk packages or a single Go binary, with shell completions and a man page

## Quick Start

```bash
# Install (macOS and Linux)
brew tap vflame6/leaker https://github.com/vflame6/leaker
brew install --cask vflame6/leaker/leaker

# See which sources are ready and what they can search
leaker sources

# Search by email
leaker email user@example.com

# Search by domain with specific sources
leaker domain example.com -s leakcheck,dehashed

# JSONL output to a file, and the per-source tables to another
leaker email user@example.com -j -o results.jsonl --stats-file run.json

# Many targets from a file, everything each API has
leaker email -l emails.txt --all
```

See [Install](https://github.com/vflame6/leaker/wiki/Install) for Docker, packages and `go install`.

## How It Works

Leaker reads the targets (an argument, a file with `-l`, or STDIN) and hands each one to every selected source. Each source has its own worker and queue of targets:

1. **Search** - the source queries its API, page by page, within `--max-results` and `--max-requests`. Every request waits the source's rate limit, failed requests are retried when the API is busy, and errors are classified (authentication, quota, rate limit).
2. **Collect** - when every source has finished a target, its results are gathered. Results from the local database come first.
3. **Filter** - only results that match the target are kept: the same email, an address or URL in the searched domain, the same phone number, or text containing the username or keyword (disable with `--no-filter`).
4. **Deduplicate** - identical records from different sources are kept once (disable with `--no-deduplication`).
5. **Store** - new results are saved to the local SQLite database (disable with `--no-write-db`), so `-s local` can find them later without spending API credits.
6. **Output** - results are written to stdout and/or a file in plain text or JSONL, followed by any truncation notice and, with `--stats`, the target's summary table.

Targets are written in input order. Fast sources do not wait for slow ones, and `-t` caps how many targets are in progress at once.

## Result Fields

Each result can contain any combination of the following fields:

| Field | Description |
|-------|-------------|
| `email` | Email address found in the leak |
| `username` | Username or login |
| `password` | Plaintext password |
| `hash` | Password hash |
| `salt` | Salt used with the hash |
| `ip` | IP address associated with the leak |
| `phone` | Phone number |
| `name` | Full name or display name |
| `database` | Name of the breached database (plain output shows it with `-M`; JSON always includes it) |
| `url` | URL associated with the leaked credential |

Sources may add their own fields, such as `category`, `date`, `stealer_family`, `computer_name`, `log_date` or `ip_geo`. In plain output they follow the standard fields; in JSON they are under `extra`.

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | The run finished, with or without leaks |
| `1` | A runtime error, for example every source failed for a target |
| `2` | A usage or configuration problem; nothing was searched |
| `130` | Interrupted with Ctrl-C (SIGINT) or SIGTERM |

## Support

Questions, issues, or feature requests? Open an issue on [GitHub](https://github.com/vflame6/leaker/issues).

Follow development updates on [Telegram](https://t.me/vflame6).

## Links

- **GitHub:** [github.com/vflame6/leaker](https://github.com/vflame6/leaker)
- **Releases:** [github.com/vflame6/leaker/releases](https://github.com/vflame6/leaker/releases)
- **Issues:** [github.com/vflame6/leaker/issues](https://github.com/vflame6/leaker/issues)
- **Author:** Maksim Radaev/[@vflame6](https://github.com/vflame6)
