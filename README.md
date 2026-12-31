# Esp-adblock

<img src="docs/icon-512.png" alt="ESP AdBlock icon" width="300" /> 

A hardened **Pi-hole-style DNS ad-blocker** for **ESP8266** and **ESP32 / C3 / S3** — no PSRAM
required. The blocklist lives in flash as a Bloom filter, the dashboard is a full SPA, and both
firmware and blocklist update over WiFi.

| | |
|---|---|
| **Targets** | ESP8266 (ESP-12, 4 MB) · ESP32 · ESP32-C3 · ESP32-S3 |
| **Blocklist** | ~620k domains · ~0.93 MB flash · ~1.5 B/domain · ~0.33% false positive · O(1) RAM |
| **Dashboard** | live stats, per-client table, world map, blocked events, rules editor |
| **Updates** | blocklist via browser → `/upload`; firmware via `/update` or ArduinoOTA |
| **Extras** | PAC URL blocking, plain-HTTP DoH, SafeSearch, CNAME-cloaking defense, per-client pause |

## Install from the browser

Flash straight from Chrome/Edge over USB — no toolchain:

**[joaoeudes7.github.io/esp-adblock](https://joaoeudes7.github.io/esp-adblock/)**

Pick your board (ESP8266 / ESP32 / C3 / S3), erase, install, then set Wi-Fi on the same page.
The page is rebuilt and deployed by CI for every push to `main` (`.github/workflows/pages.yml`).

## Screenshots

**Dashboard** — live metrics, destination map, recent blocks and clients:

![Dashboard](docs/dashboard.png)

**Advanced settings** — blocking mode, lists/rules, privacy/network, upstream DNS and maintenance:

![Advanced settings](docs/advanced-settings.png)

## Quick start

```bash
cp config.env.example config.env      # WiFi + WEB_USER / WEB_PASS
python3 tools/build_bin_list_block.py data/blocklist.bin
pio run -e esp8266 -t upload          # or -e c3 | esp32dev | esp32s3
pio run -e esp8266 -t uploadfs
```

Open **http://esp-adblock.local**. No `config.env`? Leave `WIFI_SSID` empty and use SmartConfig
(ESP-Touch). No PlatformIO? Use the hosted browser installer at
[joaoeudes7.github.io/esp-adblock](https://joaoeudes7.github.io/esp-adblock/) (source:
[`installer/`](installer/README.md)). Use a current PlatformIO (the distro/apt package is too old).

## What it does

**Blocking**
- DNS sinkhole on **UDP/TCP :53** — blocks a domain **and all its subdomains** (query-time suffix).
- Bloom bitmap in flash (`BLM1`/`BLM2`) + optional hostname regexes (`RGX1`); reply with the
  device IP (block page), `0.0.0.0`, or `NXDOMAIN`.
- Multi-source builder (~620k domains): StevenBlack, Hagezi Ultimate/TIF.mini/DoH, OISD Big,
  Turtlecute, EasyList/EasyPrivacy, hBlock, AdGuard.
- Rules in `/rules.cfg`: block / allow / keyword / wildcard, plus AdGuard `||host^` / `@@` syntax.
- CNAME-cloaking defense, TTL clamp, DNS-rebinding guard, SafeSearch, connectivity-check
  allowlist, per-client pause, IPv4-only mode.
- Extra paths: DoH over plain HTTP (`/dns-query`) and PAC/WPAD with `url` rules (drop
  `/js/ads.js` without a proxy or certificate).

**Dashboard** (`http://esp-adblock.local/`)
- Live blocked/allowed/cached, blocklist size, per-client counts, recent-blocked stream,
  world destination map, GAFM provider share, DNSSEC `AD` %, RTT/VCC/CPU/heap diagnostics.
- Controls: pause/resume, block mode, TTL, IPv4-only, keyword, SafeSearch, rebind guard, rules,
  local records, privacy headers, PAC, blocklist upload, firmware OTA, Wi-Fi change.
- Counters and the destination map persist in `/stats.cfg`; `-D BOOT_DEBUG=1` adds `/boot.cfg`
  crash forensics.

**Device**
- Four targets, CPU governor (80 MHz idle) and a DNS-first loop.
- Async upstream forwarder: up to 4 resolvers, auto-picks the fastest, TTL-aware response cache.
- Basic auth + CSRF on mutating endpoints, status LED, mDNS, SmartConfig/Improv provisioning.

## How it works

The bitmap is read from flash, so RAM stays O(1) regardless of list size, and a non-blocked
lookup usually costs 1–2 flash reads (the filter short-circuits on the first zero bit).

```
query in ──▶ extract domain ──▶ FNV-1a hash (+ parent suffixes)
         ──▶ probe the flash Bloom bitmap
              ├─ blocked ──▶ answer device IP / 0.0.0.0 / NXDOMAIN
              └─ allowed ──▶ forward upstream, relay the reply
```

**Engineered for a tiny memory/CPU budget**

- **Blocklist never enters RAM** — the bitmap is read in place from flash; no per-domain index.
- **Constant work per query** — fixed-size buffers and no heap allocation on the DNS hot path;
  a non-member costs ~2 flash reads (fewer when the response cache answers).
- **Async forwarding** — queries go upstream immediately and are matched by txid in an in-flight
  table, so web/OTA never wait on a resolver; TCP :53 fallback advances one step per loop.
- **TTL-aware response cache** cuts repeated upstream lookups.
- **Flash writes are deferred** to idle windows (stats, boot record), never inside the DNS path.
- **CPU governor** drops to 80 MHz when idle and ramps up under load.
- **No TLS on the device** — the browser does HTTPS for blocklist/firmware uploads.

### Memory & flash by target

| Target | Static RAM | Firmware | Blocklist FS | List capacity |
|---|---|---|---|---|
| **ESP8266** (4 MB, `4m2m`) | 54 KiB / 80 KiB | 0.61 MB (1 MB slot) | 2 MB | ~1.3 M domains |
| **ESP32** (DevKit, 4 MB) | 110 KiB / 320 KiB | 1.07 MB (1.5 MB slot) | 0.98 MB | ~620 k |
| **ESP32-C3** (4 MB) | 104 KiB / 320 KiB | 1.06 MB (1.5 MB slot) | 0.98 MB | ~620 k |
| **ESP32-S3** (4 MB) | 110 KiB / 320 KiB | 1.02 MB (1.5 MB slot) | 0.98 MB | ~620 k |

Static RAM is `.data + .bss` from the build. The ESP8266 keeps ~16 KiB of free heap under live
traffic (low-water ~10 KiB measured); the ESP32 family fits the default 620k-domain list
(~0.93 MB) in its blocklist partition with room for metadata, while the ESP8266's 2 MB filesystem
holds ~1.3M. `--bits N` trades capacity for a different false-positive rate.

## Configure

`config.env` is baked at build by `tools/gen_config.py`: `WIFI_SSID`, `WIFI_PASS`, `WEB_USER`,
`WEB_PASS`, `WIFI_IP/GW/DNS/HOST`, `UPSTREAM_DNS`, `BLOCK_MODE`, `IPV4_ONLY`, `KEYWORD_BLOCK`,
`REBIND_GUARD`, `SAFESEARCH`, `PRIVACY_LEVEL`.

**WiFi order:** `/wifi.cfg` (baked) → NVS (SmartConfig) → `secrets.h`. Hold **BOOT** at power-on to
re-provision, or use **Advanced settings → Wi-Fi → Change** (tests the network before saving).

### Blocklists

```bash
python3 tools/build_bin_list_block.py OUT.bin [URL|FILE ...]
```

Accepts **hosts files**, **plain domain lists** and **AdGuard rules** (`||host^`, `@@` allow).
Only bare hosts are accepted; rules with paths, wildcards or `$` modifiers are dropped (they are
scoped finer than DNS can honour). Default sources are built in; `--bits N` trades size for
false positives, `--no-gafam` omits the GAFM section (writes BLM1 when no regexes are added),
`--regex FILE` adds hostname patterns. Entries covered
by a parent rule are pruned. A missing source aborts the build (`--allow-missing` to override).

### Geo map

```bash
python3 tools/build_geo_table.py dbip-country-lite-YYYY-MM.csv.gz   # -> src/geo_table.h
python3 tools/build_world_svg.py ne_110m_admin_0_countries.geojson  # -> web/world.svg
```

Regenerate monthly; DB-IP Lite is **CC BY 4.0** (attribution required).

## Updates (no USB)

- **Blocklist** — dashboard → Blocklist → paste URL → **Download & upload**. The browser fetches
  it over HTTPS and POSTs to `/upload`; the device never does TLS. The URL must allow CORS
  (`raw.githubusercontent.com`, `cdn.jsdelivr.net`). Weekly CI list:
  `https://raw.githubusercontent.com/joaoeudes7/esp-adblock/blocklist/blocklist.bin`.
- **Firmware** — dashboard → Firmware → OTA (`/update`), or:
  ```bash
  pio run -e esp8266 -t upload --upload-port esp-adblock.local --upload-protocol espota
  ```
- ESP8266 `4m2m`: 2 MB blocklist FS + ~1 MB OTA slot. The ESP32 layout uses a 0.98 MB blocklist
  partition and two 1.5 MB app slots.

UI sources live in `web/index.html`, `web/blocked.html` and `web/world.svg`; `tools/build_web.py`
inlines them into `src/page.h` (served from flash).

## Security

Mutating endpoints require **Basic Auth** (`WEB_USER`/`WEB_PASS`) plus the
`X-Requested-With: esp-adblock` CSRF header; `/stats.json`, `/events` and `/rules` also require
auth. Everything is plain HTTP on :80 (no TLS budget) — treat LAN access as trusted. Change the
default password before exposing the device, and keep in mind that DNS-over-HTTPS/Private DNS on a
client bypasses the sinkhole.

## Use it

```bash
dig @<esp-ip> doubleclick.net   # -> <esp-ip>  (blocked)
dig @<esp-ip> github.com        # -> real IP   (forwarded)
```

Point the client's (or router's) DNS at the device. A blocked HTTP request loads the block page
with **Allow this site** / **Continue for 5 minutes** (`GET /allow`, CSRF-gated); HTTPS shows a
certificate error, the usual sinkhole limitation.

## Troubleshooting

- **ModemManager** grabs the C3 serial port — stop it and add a udev rule:
  `ATTRS{idVendor}=="303a", ENV{ID_MM_DEVICE_IGNORE}="1"`.
- Blocked replies must contain only the question + answer (no EDNS OPT), or clients see them as
  malformed.
- Client-side DoH (Firefox, Android Private DNS) bypasses the device; point it at the device or
  disable it.

## Roadmap

- DHCP server mode (advertise itself as DNS) for true plug-and-play.

## Credits & License

MIT — see [LICENSE](LICENSE). The original copyright notice is retained.
Geo data: **DB-IP Lite** (CC BY 4.0). UI: Alpine.js (CSP build) + Lucide.
