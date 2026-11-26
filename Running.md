# Running Leaker

> Learn about running leaker with practical examples and expected output

For all flags and options, see the [Usage](https://github.com/vflame6/leaker/wiki/Usage) page. This page covers common workflows with example commands and output (the results shown are made up).

## Basic Usage

### Search by Email

```bash
leaker email user@example.com
```

```
    __           __
   / /__  ____ _/ /_____  _____
  / / _ \/ __ `/ //_/ _ \/ ___/
 / /  __/ /_/ / ,< /  __/ /
/_/\___/\__,_/_/|_|\___/_/ v1.9.1

Made by Maksim Radaev (@vflame6)

[INFO] Loading provider config from /home/user/.config/leaker/provider-config.yaml
[WARN] 4 of 17 sources active; 13 skipped (no key)
[INFO] Enumerating leaks for user@example.com
[INFO] Saving results to the local database /home/user/.config/leaker/leaker.db
email:user@example.com, password:hunter2
email:user@example.com, username:johndoe, hash:5f4dcc3b5aa765d61d8327deb882cf99
[INFO] Found 2 leaks for user@example.com in 1.2s
```

Results go to STDOUT; the messages go to STDERR.

### See What Each Source Did

Add `--stats` for a table of every source's status after each target:

```bash
leaker email user@example.com --stats
```

```
email:user@example.com, password:hunter2
email:user@example.com, username:johndoe, hash:5f4dcc3b5aa765d61d8327deb882cf99
SOURCE           STATUS   FETCHED  KEPT  REQUESTS  CREDITS   TIME
breachdirectory  no key   -        -     -         -         -
dehashed         ok       2 of 2   1     1         95 left   1.2s
hudsonrock       ok       0        0     1         -         640ms
leakcheck        ok       1 of 1   1     1         399 left  510ms
proxynova        ok       1 of 1   0     1         -         820ms
...
[INFO] Found 2 leaks for user@example.com in 1.2s
```

The table goes to STDERR, with a row for every selected source (shortened here). See [Usage](https://github.com/vflame6/leaker/wiki/Usage#summary-table) for its columns and statuses.

### Search by Username

```bash
leaker username johndoe
```

### Search by Domain

Find all leaked credentials for a domain:

```bash
leaker domain example.com
```

Domain searches match addresses in the domain and its subdomains, and URLs on them.

### Search by Keyword

Search for any keyword across breach databases:

```bash
leaker keyword "company name"
```

### Search by Phone Number

Formatting does not matter; leaker keeps the digits:

```bash
leaker phone "+1 (555) 234-1096"
```

## Many Targets

### From a File

```bash
leaker email -l emails.txt
```

Every line is one target; lines that are not valid for the search type are skipped with a message. Targets are written in the order of the file (with `--stats`, each with its own table). Up to 10 targets are in progress at once; change it with `-t`:

```bash
leaker email -l emails.txt -t 4
```

### From STDIN

```bash
cat emails.txt | leaker email
echo "user@example.com" | leaker email
```

## Source Selection

### Use Specific Sources

```bash
leaker email user@example.com -s leakcheck,dehashed
```

A source you name must have its key and support the search type, or the run stops before sending anything (exit code 2).

### List the Sources

```bash
leaker sources
```

```
[INFO] Keys are read from /home/user/.config/leaker/provider-config.yaml
Source groups:
  online   all online API sources (default)
  all      every source including local
  local    local SQLite database

Available sources:
SOURCE           KEY         TYPES                                INTERVAL  PAGE   MAX
breachdirectory  missing     email username domain keyword phone  1s        -      -
breachhouse      missing     domain                               1s        200    200
dehashed         configured  email username domain keyword phone  100ms     10000  10000
flare            missing     email domain                         1s        10000  -
hibr             missing     domain                               1s        -      -
hudsonrock       optional    email username domain                100ms     -      -
intelx           configured  email username domain keyword phone  1s        100    1000
leakcheck        configured  email username domain keyword phone  333ms     1000   -
leaklookup       missing     email username domain phone          1s        -      -
leakradar        missing     email username domain                200ms     100    -
leaksight        missing     email username domain phone          500ms     -      -
local            -           email username domain keyword phone  -         -      -
osintleak        missing     email username domain phone          500ms     100    -
proxynova        not needed  email username domain keyword phone  667ms     100    100
snusbase         missing     email username domain                500ms     -      -
spycloud         missing     email username domain phone          1s        1000   -
weleakinfo       missing     email username domain                200ms     1000   1000
whiteintel       missing     email username domain                5s        5000   -
```

## Getting More Results

By default each source fetches up to 1000 records in up to 10 requests per target (for Intelligence X, 10 file reads). When results are left behind, a notice says so:

```
[WARN] dehashed: 1000 of 4213 fetched; raise --max-results or use --all
[WARN] intelx: 14 fetched from 10 of 57 files; raise --max-requests (default 10 for intelx) or use --all
```

Raise the limits, or fetch everything each API serves:

```bash
leaker domain example.com --max-results 5000
leaker domain example.com --max-requests 20
leaker domain example.com --all
leaker domain example.com --all --max-requests 10   # everything, but at most 10 requests per source
```

Requests can cost API credits: `--max-requests` is the guard, and the `CREDITS` column of `--stats` shows what the APIs report.

## Output Options

### Save to File

```bash
leaker email user@example.com -o results.txt
```

If the file already exists, use `--overwrite` to replace it:

```bash
leaker email user@example.com -o results.txt --overwrite
```

### JSONL Output

Output results as one JSON object per line - ideal for parsing and pipeline integration:

```bash
leaker email user@example.com -j
```

```json
{"source":"leakcheck","target":"user@example.com","email":"user@example.com","password":"hunter2","database":"Collection1"}
{"source":"hudsonrock","target":"user@example.com","email":"user@example.com","url":"https://login.example.com","extra":{"computer_name":"DESKTOP-1","stealer_family":"RedLine"}}
```

JSON always includes `database` when the source names one; source-specific fields are under `extra`.

Combine JSONL with file output:

```bash
leaker email user@example.com -j -o results.jsonl
```

### Verbose Output

Show which source each result came from:

```bash
leaker email user@example.com -v
```

```
[leakcheck] email:user@example.com, password:hunter2
[dehashed] email:user@example.com, username:johndoe, hash:5f4dcc3b5aa765d61d8327deb882cf99
```

### Breach Names

Add the name of the breached database to plain output:

```bash
leaker email user@example.com -M
```

```
email:user@example.com, password:hunter2, database:Collection1
email:user@example.com, username:johndoe, hash:5f4dcc3b5aa765d61d8327deb882cf99, database:LinkedIn2012
```

### Quiet Mode

Print only the results - no banner, messages or tables:

```bash
leaker email user@example.com -q
```

```
email:user@example.com, password:hunter2
email:user@example.com, username:johndoe, hash:5f4dcc3b5aa765d61d8327deb882cf99
```

### Per-Source Statistics

Print every target's table with `--stats`, or save the tables as JSON and query them:

```bash
leaker email -l emails.txt --stats-file run.json
jq -r '.targets[].sources[] | select(.status == "truncated") | .source' run.json | sort | uniq -c
```

## Pipeline Integration

### Pipe Results to Other Tools

```bash
leaker domain example.com -q -j | jq -r '.password // empty' | sort -u > passwords.txt
```

Extract unique emails from a domain search:

```bash
leaker domain example.com -q -j | jq -r '.email // empty' | sort -u
```

## Proxy

Route all traffic through a proxy (e.g., Burp Suite):

```bash
leaker email user@example.com --proxy http://127.0.0.1:8080
```

For proxies with self-signed certificates:

```bash
leaker email user@example.com --proxy http://127.0.0.1:8080 --insecure
```

SOCKS5 works too (`socks5h://` resolves names through the proxy):

```bash
leaker email user@example.com --proxy socks5h://127.0.0.1:9050
```

Without `--proxy`, leaker uses `HTTPS_PROXY`, `HTTP_PROXY` and `NO_PROXY` from the environment.

## Local Database

Every result shown is also saved to the local database. Search it again without spending API credits:

```bash
leaker email user@example.com -s local       # the local database only
leaker email user@example.com -s all         # the online sources and the local database
```

Do not save this run's results, or clear the database:

```bash
leaker email user@example.com --no-write-db
leaker -C
```

## Disabling Filters

### No Deduplication

By default, leaker removes duplicate results across sources. To keep all results:

```bash
leaker email user@example.com --no-deduplication
```

### No Filtering

By default, leaker keeps only results that match the target. To include all results returned by sources:

```bash
leaker email user@example.com --no-filter
```

## Docker

Run leaker in a container; the `leaker` volume keeps the provider config and the local database:

```bash
docker run --rm -v leaker:/home/app ghcr.io/vflame6/leaker email user@example.com
```

With a provider config you already have:

```bash
docker run --rm -v leaker:/home/app \
  -v "$HOME/.config/leaker/provider-config.yaml:/keys/provider-config.yaml:ro" \
  ghcr.io/vflame6/leaker email user@example.com -p /keys/provider-config.yaml
```

See [Install](https://github.com/vflame6/leaker/wiki/Install#docker) for more.
