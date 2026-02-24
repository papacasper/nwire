# nwire

A lightweight NordVPN WireGuard client for Linux with smart city search, fuzzy matching, geographic fallback, and split-tunneling. No daemon, no GUI — just a single bash script.

## Features

- **Smart city search** — type a city name and nwire finds the right server automatically
- **Fuzzy matching** — typos like `seatle` resolve to `seattle`
- **Geographic fallback** — cities not in NordVPN's network (e.g. `portland`) resolve to the nearest available city via geocoding
- **Split-tunnel by default** — local network traffic never goes through the VPN
- **Ad & censorship blocking DNS** — defaults to [dns.papacasper.com](https://dns.papacasper.com), a public DNS resolver with ad and censorship blocking (override with `--dns`)
- **Secure token storage** — access token stored at `600` permissions, never logged
- **XDG-compliant paths** — respects `$XDG_CONFIG_HOME` and `$XDG_CACHE_HOME`
- **JSON status output** — machine-readable status for scripting
- **24h server cache** — country/city metadata cached locally to reduce API calls

## Requirements

| Command | Package (Arch) | Package (Debian/Ubuntu) |
|---------|---------------|------------------------|
| `wg` / `wg-quick` | `wireguard-tools` | `wireguard-tools` |
| `ip` | `iproute2` | `iproute2` |
| `curl` | `curl` | `curl` |
| `python3` | `python` | `python3` |
| `sudo` | `sudo` | `sudo` |
| `timeout` | `coreutils` | `coreutils` |

`resolvconf` or equivalent is required for DNS management (provided by `openresolv` on Arch, `resolvconf` on Debian/Ubuntu).

## Installation

```bash
git clone https://github.com/papacasper/nwire ~/dev/nwire
chmod +x ~/dev/nwire/nwire
ln -s ~/dev/nwire/nwire ~/bin/nwire
```

`~/bin` is on `$PATH` by default on most Linux distributions. If it isn't, add `export PATH="$HOME/bin:$PATH"` to your shell config.

## Getting a NordVPN Access Token

1. Log in to [my.nordaccount.com](https://my.nordaccount.com)
2. Go to **Services → NordVPN**
3. Scroll to **Access token** and generate a new token

On first run, nwire will prompt for the token and save it to `~/.config/nwire/token` (mode `600`). You can also set it via environment variable:

```bash
export NWIRE_TOKEN="your_token_here"
```

Or place it directly in the token file:

```bash
install -m 600 /dev/null ~/.config/nwire/token
echo "your_token_here" > ~/.config/nwire/token
```

## Usage

```
nwire [options]
```

### Options

```
--country CODE       Two-letter country code (optional if --city is provided)
--city NAME          City name (auto-detects country, supports fuzzy matching)
--dns HOST           DNS server (default: dns.papacasper.com)
--force-dns          Route DNS outside VPN tunnel (⚠ may leak DNS queries)
--disconnect         Disconnect the VPN
--status             Show connection status
--json               JSON output for --status
-q, --quiet          Suppress info/success messages (errors still shown)
-v, --verbose        Verbose output
-V, --version        Show version
-h, --help           Show help
```

### Examples

```bash
# Connect to a country (random server)
nwire --country us
nwire --country gb

# Connect to a city (country auto-detected)
nwire --city london
nwire --city "new york"
nwire --city tokyo

# Fuzzy match — corrects typos
nwire --city seatle        # → Seattle, US

# Geographic fallback — finds nearest available city
nwire --city portland      # → Seattle, US (~145 miles)
nwire --city "silicon valley"  # → San Francisco, US

# Explicit country + city (skips country auto-detection, slightly faster)
nwire --country us --city dallas

# Use a custom DNS server
nwire --city amsterdam --dns 1.1.1.1

# Disconnect
nwire --disconnect

# Show status
nwire --status
nwire --status --json
```

## Configuration File

Optional config file at `~/.config/nwire/nwire.conf`. CLI flags always override config values.

```ini
# ~/.config/nwire/nwire.conf
COUNTRY_CODE=us
CITY=seattle
DNS_SERVER=dns.papacasper.com
DNS_FORCE=0
VERBOSE=0
```

## DNS

By default, nwire routes DNS through the VPN tunnel using `dns.papacasper.com` — a public resolver with ad blocking and censorship filtering.

If `dns.papacasper.com` cannot be resolved at connect time, nwire automatically falls back to NordVPN's own DNS (`103.86.96.100`) with a warning.

### `--force-dns`

Routes the DNS server's IP **outside** the VPN tunnel via your physical interface. This is useful if you're running a local/LAN DNS server that the VPN would otherwise make unreachable. Note that with `--force-dns` enabled, DNS queries are sent before the VPN tunnel and may be visible to your ISP.

```bash
nwire --city london --dns 192.168.1.1 --force-dns
```

## Split-Tunneling

nwire uses split-tunneling by default. The WireGuard `AllowedIPs` excludes all private/reserved ranges:

- `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` (RFC1918)
- `127.0.0.0/8` (loopback)
- `169.254.0.0/16` (link-local)
- `224.0.0.0/4` (multicast)

This means traffic to your LAN, localhost, and local services is never tunnelled.

The VPN endpoint's IP is automatically added as a direct route via your physical gateway (`PostUp`/`PreDown` hooks) to prevent routing loops.

## File Locations

| Path | Purpose |
|------|---------|
| `~/.config/nwire/token` | NordVPN access token (mode `600`) |
| `~/.config/nwire/nwire.conf` | Optional config file |
| `~/.config/nwire/wireguard/NordVPN.conf` | Generated WireGuard config (mode `600`) |
| `~/.cache/nwire/nord_countries.json` | Cached country/city metadata (24h TTL) |

## Status & Scripting

```bash
# Human-readable status
nwire --status

# JSON output for scripting
nwire --status --json
# {"connected":1,"tunnel":"NordVPN","public_ip":"185.229.59.180"}
# {"connected":0,"tunnel":"NordVPN","public_ip":null}
```

## How Smart City Search Works

1. **Exact match** — normalizes input and compares against NordVPN's city list
2. **Fuzzy match** — checks if the query is a substring of a city name or vice versa
3. **Geographic fallback** — geocodes the query via [Nominatim (OpenStreetMap)](https://nominatim.openstreetmap.org) and finds the nearest NordVPN city using the Haversine formula

## License

[MIT](LICENSE)
