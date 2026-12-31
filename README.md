<div align="center">

<img src="docs/icon-512.png" alt="" width="160" />

# ESP AdBlock

Network-wide ad blocking on an ESP8266 or ESP32. No PSRAM, no server.

**[Install from your browser](https://joaoeudes7.github.io/esp-adblock/)** · [Reference](docs/reference.md) · [License](LICENSE)

</div>

![Dashboard](docs/dashboard.png)

## Features

- Blocks ads, trackers and their subdomains by DNS, for every device on the network
- About 690k domains stored in under 1 MB of flash
- Web dashboard with live stats, per-device pause and custom rules
- Blocklist and firmware updates over Wi-Fi

Supports ESP8266 (4 MB), ESP32, ESP32-C3 and ESP32-S3.

## Install

**In the browser** (Chrome or Edge, over USB): open the [installer](https://joaoeudes7.github.io/esp-adblock/), pick your board, install and enter your Wi-Fi.

**With PlatformIO:**

```bash
cp config.env.example config.env      # Wi-Fi and panel password
python3 tools/build_bin_list_block.py data/blocklist.bin
pio run -e esp8266 -t upload          # or c3 | esp32dev | esp32s3
pio run -e esp8266 -t uploadfs
```

## Use

Set your router's DNS (or each device's) to the board's IP address, then open `http://esp-adblock.local`.

```bash
dig @<esp-ip> doubleclick.net   # blocked: answers with the board's IP
dig @<esp-ip> github.com        # forwarded: answers with the real IP
```

> [!IMPORTANT]
> Change the default panel password. The dashboard is plain HTTP, so only run it on a network you trust.
> Devices using DNS-over-HTTPS or Private DNS bypass the blocker.

## Credits

MIT, see [LICENSE](LICENSE). Geo data: DB-IP Lite (CC BY 4.0). UI: Alpine.js and Lucide.
