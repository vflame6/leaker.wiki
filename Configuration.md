# Configuration

> Set up API keys and configure leaker for maximum coverage

## Provider Config File

Leaker reads API keys from a YAML configuration file. The default location is:

- **Linux/macOS:** `$HOME/.config/leaker/provider-config.yaml`
- **Custom path:** Use the `-p` flag or set the `LEAKER_PROVIDER_CONFIG` environment variable

The file is generated automatically on first run. Add your API keys to enable paid sources.

## Example Provider Config

```yaml
breachdirectory: [YOUR_RAPIDAPI_KEY]
dehashed: [YOUR_DEHASHED_API_KEY]
hudsonrock: [YOUR_CAVALIER_API_KEY]
intelx: [free.intelx.io:YOUR_INTELX_UUID]
leakcheck: [YOUR_LEAKCHECK_API_KEY]
leaklookup: [YOUR_LEAKLOOKUP_API_KEY]
leaksight: [YOUR_LEAKSIGHT_TOKEN]
osintleak: [YOUR_OSINTLEAK_API_KEY]
snusbase: [YOUR_SNUSBASE_ACTIVATION_CODE]
weleakinfo: [YOUR_PUBLIC_KEY:YOUR_PRIVATE_KEY]
whiteintel: [YOUR_WHITEINTEL_API_KEY]
```

## Multi-Key Load Balancing

Each source accepts a list of API keys. Leaker will distribute requests across them:

```yaml
leakcheck: [key1, key2, key3]
dehashed: [key_a, key_b]
```

This is useful for:
- Spreading API quota across multiple accounts
- Avoiding rate limits on high-volume scans
- Redundancy if one key expires

## Source-Specific Configuration

### Sources Without API Keys

These sources work without any configuration:

| Source | Notes |
|--------|-------|
| [ProxyNova](https://www.proxynova.com/tools/comb) | Free, no key required |
| [Hudson Rock](https://hudsonrock.com/) | Free tier available without key, paid Cavalier API with key |

### Sources Requiring API Keys

| Source | Key Format | How to Get |
|--------|-----------|------------|
| [BreachDirectory](https://breachdirectory.org/) | RapidAPI key | Sign up on [RapidAPI](https://rapidapi.com/) and subscribe to BreachDirectory API |
| [DeHashed](https://dehashed.com/) | API key | Paid subscription at dehashed.com |
| [Hudson Rock](https://hudsonrock.com/) | Cavalier API key | Paid Cavalier API subscription |
| [Intelligence X](https://intelx.io/) | `HOST:API_KEY` | Free tier available at intelx.io |
| [LeakCheck](https://leakcheck.io/?ref=486555) | API key | Paid subscription at leakcheck.io |
| [LeakRadar](https://leakradar.io/) | API key | Paid subscription at leakradar.io               |
| [Leak-Lookup](https://leak-lookup.com/) | API key | Paid subscription at leak-lookup.com |
| [LeakSight](https://leaksight.com/) | Token | Paid subscription at leaksight.com |
| [OSINTLeak](https://app.osintleak.com/auth/signup?referral_code=FLAME6) | API key | Paid subscription at osintleak.com |
| [Snusbase](https://snusbase.com/) | Activation code | Paid subscription at snusbase.com |
| [WeLeakInfo](https://weleakinfo.io/) | `PUBLIC_KEY:PRIVATE_KEY` | Paid subscription at weleakinfo.io |
| [WhiteIntel](https://whiteintel.io/) | API key | Paid subscription at whiteintel.io |

### Intelligence X Tiers

Intelligence X uses a `HOST:API_KEY` format. The host depends on your subscription tier:

```yaml
# Free tier
intelx: [free.intelx.io:your-uuid-here]

# Paid tier
intelx: [2.intelx.io:your-uuid-here]
```

### WeLeakInfo Composite Key

WeLeakInfo requires both a public and private key separated by a colon:

```yaml
weleakinfo: [your_public_key:your_private_key]
```

## Source Search Type Support

Not all sources support all search types. The table below shows which search types each source handles:

| Source | Email | Username | Domain | Keyword | Phone |
|--------|:-----:|:--------:|:------:|:-------:|:-----:|
| BreachDirectory | ✅ | ✅ | ✅ | ✅ | ✅ |
| DeHashed | ✅ | ✅ | ✅ | ✅ | ✅ |
| Hudson Rock | ✅ | ✅ | ✅ | - | - |
| Intelligence X | ✅ | ✅ | ✅ | ✅ | ✅ |
| LeakCheck | ✅ | ✅ | ✅ | ✅ | ✅ |
| Leak-Lookup | ✅ | ✅ | ✅ | ✅ | ✅ |
| LeakSight | ✅ | ✅ | ✅ | ✅ | ✅ |
| OSINTLeak | ✅ | ✅ | ✅ | ✅ | ✅ |
| ProxyNova | ✅ | ✅ | ✅ | ✅ | ✅ |
| Snusbase | ✅ | ✅ | ✅ | ✅ | ✅ |
| WeLeakInfo | ✅ | ✅ | ✅ | ✅ | ✅ |
| WhiteIntel | ✅ | ✅ | ✅ | - | - |

Sources that don't support a given search type will fall back to the closest available type (usually username) to maximize coverage.

## Environment Variables

| Variable | Description |
|----------|-------------|
| `LEAKER_PROVIDER_CONFIG` | Override the default provider config file path |

## Verifying Configuration

After adding your keys, verify which sources are active:

```bash
leaker -L
```

Sources with configured keys will appear without the `*` marker. You can also run a test search to confirm everything works:

```bash
leaker email test@example.com -v
```

The `-v` flag shows which source each result came from, confirming active sources.

## Adding New Sources

Leaker has a modular source architecture. Each source implements the `Source` interface:

```go
type Source interface {
    Run(context.Context, string, ScanType, *Session) <-chan Result
    Name() string
    UsesKey() bool
    NeedsKey() bool
    AddApiKeys([]string)
    RateLimit() int
}
```

To add a new source, create a new file in `runner/sources/` implementing this interface and register it in the `AllSources` slice in `runner/sources.go`.

Contributions are welcome - open a PR on [GitHub](https://github.com/vflame6/leaker).
