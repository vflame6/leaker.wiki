# Installing Leaker

> Learn how to install and get started with Leaker

## Quick Install

### Homebrew (macOS and Linux)

This repository is its own Homebrew tap:

```bash
brew tap vflame6/leaker https://github.com/vflame6/leaker
brew install --cask vflame6/leaker/leaker
```

The cask installs the binary, the shell completions for bash, zsh and fish, and the man page (`man leaker`). The binaries are not signed or notarized, so on macOS the cask removes the quarantine flag that would stop them from running.

### Docker

Multi-arch images (linux/amd64, linux/arm64) are published to the GitHub Container Registry, tagged with the release (for example `v1.9.1`) and `latest`:

```bash
docker run --rm -v leaker:/home/app ghcr.io/vflame6/leaker email user@example.com
```

The image runs as the non-root user `app` (uid 1000). The `leaker` volume keeps its home directory, and with it the provider config and the local database (`/home/app/.config/leaker/`), between runs.

To use a provider config you already have, mount it and point `-p` at it:

```bash
docker run --rm -v leaker:/home/app \
  -v "$HOME/.config/leaker/provider-config.yaml:/keys/provider-config.yaml:ro" \
  ghcr.io/vflame6/leaker email user@example.com -p /keys/provider-config.yaml
```

On macOS the file is in `$HOME/Library/Application Support/leaker/` (see [Configuration](https://github.com/vflame6/leaker/wiki/Configuration)). On Linux it must be readable by uid 1000 inside the container.

To search a list of targets, mount its directory:

```bash
docker run --rm -v leaker:/home/app -v "$PWD:/work:ro" ghcr.io/vflame6/leaker email -l /work/emails.txt
```

### Linux Packages

Each release has `.deb`, `.rpm` and `.apk` packages for amd64, arm64 and 386 on the [Releases](https://github.com/vflame6/leaker/releases) page. They install the binary, the completions and the man page. The packages are not signed:

```bash
sudo dpkg -i leaker_*_linux_amd64.deb                    # Debian, Ubuntu
sudo dnf install ./leaker_*_linux_amd64.rpm              # Fedora, RHEL (plain rpm -i refuses unsigned packages)
sudo apk add --allow-untrusted leaker_*_linux_amd64.apk  # Alpine
```

### Pre-built Archives

Download the archive for your platform from the [Releases](https://github.com/vflame6/leaker/releases) page: `.tar.gz` for macOS and Linux, `.zip` for Windows, for amd64, arm64 and (Linux, Windows) 386.

1. Check it against `leaker_<version>_checksums.txt`, e.g. `shasum -a 256 -c --ignore-missing leaker_1.9.1_checksums.txt`
2. Extract it: the archive holds `leaker`, `README.md`, `LICENSE`, `completions/` and `manpages/leaker.1.gz`
3. Move `leaker` to a directory in your PATH

### Go

```bash
go install -v github.com/vflame6/leaker@latest
```

> **Note:** `go install` needs **Go 1.26** or later. Download it from [go.dev](https://go.dev/doc/install).

Make sure `$HOME/go/bin` is in your PATH:

```bash
# bash
echo 'export PATH=$PATH:$HOME/go/bin' >> $HOME/.bashrc
source $HOME/.bashrc

# zsh
echo 'export PATH=$PATH:$HOME/go/bin' >> $HOME/.zshrc
source $HOME/.zshrc
```

### Build from Source

```bash
git clone https://github.com/vflame6/leaker.git
cd leaker
go build -o leaker .
sudo mv leaker /usr/local/bin/
leaker --version
```

Or build a Docker image from source:

```bash
docker build --build-arg VERSION=v1.9.1 -t leaker .
docker run --rm -v leaker:/home/app leaker email user@example.com
```

## Shell Completions

Homebrew and the Linux packages install completions for bash, zsh and fish. Otherwise, load them in your shell's startup file:

```bash
# bash (~/.bashrc), also the bash 3.2 of macOS
eval "$(leaker completion bash)"

# zsh (~/.zshrc)
source <(leaker completion zsh)

# fish (~/.config/fish/config.fish)
leaker completion fish | source
```

Or save the script where your shell looks for completions: `leaker completion zsh > _leaker` in a directory on `$fpath`, or `leaker completion fish > ~/.config/fish/completions/leaker.fish`.

Completions cover commands, flags, files for `-l`, `-o`, `-p`, `--db` and `--stats-file`, and source names for `-s` (including comma-separated lists).

## Man Page

Homebrew and the Linux packages install the man page:

```bash
man leaker
```

Elsewhere, the archives include `manpages/leaker.1.gz`, or render it from the binary with `leaker man | mandoc -a`.

## Post-Install Configuration

Leaker works immediately after installation: ProxyNova and the free Hudson Rock endpoints need no API key.

Most sources need API keys. The first search creates a `provider-config.yaml` (readable by you only) at:

- **Linux:** `$HOME/.config/leaker/provider-config.yaml` (or `$XDG_CONFIG_HOME/leaker/`)
- **macOS:** `$HOME/Library/Application Support/leaker/provider-config.yaml`
- **Windows:** `%AppData%\leaker\provider-config.yaml`
- **Custom location:** the `-p` flag or the `LEAKER_PROVIDER_CONFIG` environment variable

See the [Configuration](https://github.com/vflame6/leaker/wiki/Configuration) page for setting up API keys.

## Verify Installation

```bash
leaker --version
```

List the sources, whether their keys are set, what they can search and their limits:

```bash
leaker sources
```

## Updating

```bash
# Homebrew
brew update && brew upgrade --cask vflame6/leaker/leaker

# Docker
docker pull ghcr.io/vflame6/leaker:latest

# Go
go install -v github.com/vflame6/leaker@latest
```

For packages and archives, download the new release from the [Releases](https://github.com/vflame6/leaker/releases) page.

## Uninstalling

```bash
brew uninstall --cask leaker          # keeps your API keys and local database
brew uninstall --zap --cask leaker    # also removes them
```

Without Homebrew, remove the binary, and the `leaker` directory in your config folder if you want to delete your keys and local database.
