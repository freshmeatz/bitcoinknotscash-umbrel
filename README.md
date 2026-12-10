# Bitcoin Knots Cash — umbrelOS Community App Store

A community app store for **Bitcoin Knots Cash (xBTC)** — a BLAKE2b proof-of-work fork of
Bitcoin Knots v29.4 (fair launch, 21,000,000 supply, ASERT per-block difficulty, DATUM/TIDES
mining). Source: https://gitlab.com/bitcoinknotscash-group/BitcoinKnotsCash-project

Add this store in umbrelOS: **Settings → App Store → Community App Stores →**
`https://gitlab.com/maax6049/bitcoinknotscash-umbrel`

> **Note (Dec 2026):** the xBTC project's GitHub (`github.com/BitcoinKnotsCash/BitcoinKnotsCash`)
> was removed in the wave of crypto-account takedowns. The upstream now lives on
> **GitLab** (link above) with release binaries hosted at **https://xbtcash.org/downloads/**,
> and this store has moved to GitLab to match.

## Apps

| App | ID | What it is |
|-----|----|-----------|
| **Bitcoin Knots Cash Node** | `xbtc-node` | A full xBTC node. Implements the `bitcoin` dependency so mempool/electrs/DATUM can use it. |
| **DATUM for xBTC** | `xbtc-datum` | A dedicated DATUM gateway for mining xBTC (defaults to the crypto-eire xbtc-pool). Depends on `xbtc-node`. |

## Why the node app is a custom image

The earlier community image (`ghcr.io/bitcoinknotscash/umbrel-xbtc`) shipped a **plain Bitcoin
Knots** binary built with **Bitcoin mainnet chainparams**. Installed, it loads the BTC genesis
(`000000000019d668…`) and tries to sync ~1,000,000 blocks / ~810 GB — it can never sync xBTC
(genesis `00000ff9…`, ~17k blocks). `xbtc-node/Dockerfile` fixes this by overlaying the **real
Bitcoin Knots Cash binaries** from the official `v0.2.3-xbtc` release (downloaded from
`https://xbtcash.org/downloads/` and verified against the release's published `SHA256SUMS`)
onto the umbrel scaffolding. Because the original upstream base image
(`ghcr.io/bitcoinknotscash/umbrel-xbtc`) died with the GitHub org, the Dockerfile now rebases on
this store's own last-good published image and overlays the newer binary on top.

## The two gotchas this store bakes in

The Cash binary **ignores the included `umbrel-bitcoin.conf`** — both the `[main]` port section
AND the global `rpcauth` / `rpcbind` / `rpcallowip`. So in `xbtc-node/docker-compose.yml`,
everything is forced on the command line via `BITCOIND_EXTRA_ARGS`:

- `-rpcbind=0.0.0.0 -rpcallowip=10.21.0.0/16` — otherwise RPC binds only `127.0.0.1` and no
  other app can reach it.
- `-rpcuser=… -rpcpassword=…` — otherwise all RPC auth is rejected (the conf's `rpcauth` is ignored).
- `-rpcport`/`-port`/`-bind`/`-whitebind` — otherwise it falls back to the chain defaults (8555/8556).

## Build

The node image is built by **`.gitlab-ci.yml`** (kaniko; on a pushed version tag, a manual
"Run pipeline", or a change to `xbtc-node/Dockerfile`) and pushed to this project's **GitLab
Container Registry** (`registry.gitlab.com/<namespace>/<repo>/umbrel-xbtc-cash`). It needs the
project's Container Registry enabled and available CI minutes / a runner (gitlab.com's free
shared runners require a verified account). `.github/workflows/build-images.yml` is kept as a
**GHCR fallback** in case the GitLab build is unavailable. Either way, pin the matching
`image:` in `xbtc-node/docker-compose.yml`.

## Install

1. Add this store: **Settings → App Store → Community App Stores →** this repo's URL.
2. Install **Bitcoin Knots Cash Node** (`xbtc-node`) and let it sync the xBTC chain
   (BLAKE2b, genesis `00000ff9…`, ~17k blocks — not the 810 GB BTC chain).
3. Install **DATUM for xBTC** (`xbtc-datum`); its `bitcoin` dependency resolves to `xbtc-node`
   automatically, and `hooks/pre-start` wires the node's RPC into the DATUM config.
4. Open DATUM's dashboard — default admin login **`admin` / `umbrelxbtc`** (shown on the app's
   Umbrel page; **change it** in the Config tab). It defaults to the crypto-eire xbtc-pool (TIDES).
   Set `mining.pool_address` to a valid xBTC address first — until you do, DATUM logs
   `Could not generate output script for pool addr` and won't build templates.
5. Point your BLAKE2b miners at this device's IP on the Stratum port (host `23349`), with the
   **username set to your xBTC payout address** plus an optional worker:
   `<your-xbtc-address>.<worker>`. With `datum.pool_pass_full_users` (the default), the pool credits
   the address in the miner's username — `mining.pool_address` is only a fallback and does **not**
   override it.

The node image is currently published to GHCR
(`ghcr.io/freshmeatz/umbrel-xbtc-cash:v0.2.3-xbtc`, built by the GitHub Action) because
gitlab.com's free shared runners need a verified account. Once a GitLab runner is available,
`.gitlab-ci.yml` builds the same image to
`registry.gitlab.com/maax6049/bitcoinknotscash-umbrel/umbrel-xbtc-cash:v0.2.3-xbtc`; make that
package public (Settings → Packages & registries) and switch the `image:` pin to it. Either
image is public, so both apps install without a manual build.

## Theming (DATUM dashboard)

`xbtc-datum` ships a small nginx **theme sidecar** that reverse-proxies the DATUM gateway
dashboard and, via `sub_filter`, injects the Crypto-Éire colours, logo and wordmark so the
dashboard matches crypto-eire.com. The whole nginx config (including the minified CSS) is
**base64-embedded in `xbtc-datum/docker-compose.yml`**, not bind-mounted — umbrelOS does not
copy non-`data/` app subdirs into app-data, so a bind mount there comes up as an empty dir.
The header logo is loaded from `crypto-eire.com`, so a themed dashboard needs internet for that
one image. To change the theme: edit `xbtc-datum/theme/assets/crypto-eire.css`, then run
`python3 xbtc-datum/theme/build.py` to regenerate the embedded config, and bump the app version.

## Status

**Tested working on umbrelOS.** The node syncs to the network tip and implements the `bitcoin`
dependency; DATUM connects to the node and the pool with its Stratum V1 server live, builds
block templates from the node, and serves the Crypto-Éire-themed dashboard.

## Credits & licenses

This store only packages and themes existing software for umbrelOS; it claims no ownership of
it. Copyrights, trademarks and logos belong to their respective owners. Attribution below is
taken from the source trees that are actually built/run.

### DATUM Gateway — MIT License

The `xbtc-datum` app runs the **DATUM Gateway**.
Source: https://github.com/OCEAN-xyz/datum_gateway

> Copyright (c) 2024-2026 Bitcoin Ocean, LLC, Jason Hughes, and individual contributors
> (in-source header: "Copyright (c) 2024-2025 Bitcoin Ocean, LLC & Jason Hughes")

Released under the **MIT License**. The DATUM Gateway `LICENSE` additionally reserves the
**"DATUM" name and logos** as trademarks of Mummolin, Inc. / Bitcoin OCEAN, LLC — the MIT grant
does **not** license those marks. Accordingly, the Crypto-Éire dashboard theme **replaces** the
DATUM logo and wordmark with Crypto-Éire branding rather than reusing the DATUM marks; "DATUM"
appears here only descriptively, to say which software is run. The container image built/run is
`ghcr.io/horizon-btc/datum:v1.15-blake2b`, a BLAKE2b build of DATUM published by **horizon-btc**
(https://github.com/horizon-btc); no separate public source tree for that build was found.

### Bitcoin Knots Cash (xBTC node) — MIT License

The `xbtc-node` app runs **Bitcoin Knots Cash** binaries.
Source: https://gitlab.com/bitcoinknotscash-group/BitcoinKnotsCash-project
(binaries: https://xbtcash.org/downloads/ ; formerly github.com/BitcoinKnotsCash/BitcoinKnotsCash, removed Dec 2026)

> Copyright (c) 2009-2025 The Bitcoin Core developers
> Copyright (c) 2009-2025 Bitcoin Developers

Released under the **MIT License** (`COPYING`). Bitcoin Knots Cash is a derivative of
**Bitcoin Knots v29.4** (https://github.com/bitcoinknots/bitcoin) and **Bitcoin Core**
(https://github.com/bitcoin/bitcoin) — with thanks to their developers.

### Other components

- **Crypto-Éire** — https://crypto-eire.com — the default xBTC DATUM/TIDES pool; its logo and
  brand colours are reproduced by the dashboard theme. "Crypto-Éire" and its logo belong to that
  project.
- **nginx** — https://nginx.org (2-clause BSD) — the dashboard theme sidecar.
- **Tor** and **i2pd** — the node's privacy sidecars, via Umbrel's published images.
- umbrelOS app scaffolding and the upstream `umbrel-xbtc` community image.
