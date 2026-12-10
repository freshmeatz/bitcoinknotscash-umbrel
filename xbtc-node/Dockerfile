# Bitcoin Knots Cash (xBTC) node image for umbrelOS.
#
# WHY THIS EXISTS: the upstream community image (ghcr.io/bitcoinknotscash/umbrel-xbtc)
# ships a PLAIN Bitcoin Knots binary built with BITCOIN mainnet chainparams. On start it
# loads the BTC genesis (000000000019d668…) and tries to sync ~1M blocks / 810 GB — it can
# never sync xBTC. This image fixes that by overlaying the REAL Bitcoin Knots Cash binaries
# (BLAKE2b, xBTC genesis 00000ff9…) from the official source release onto the same umbrel
# wiring + node dashboard, so it works out of the box.
#
# Source of truth: https://gitlab.com/bitcoinknotscash-group/BitcoinKnotsCash-project
# (the GitHub repo github.com/BitcoinKnotsCash/BitcoinKnotsCash was taken down 2026-12;
# release binaries are now published at https://xbtcash.org/downloads/ .)
#
# NOTE ON THE BASE: the base provides the umbrel entrypoint/frontend scaffolding; its
# bitcoind is fully replaced here. The original upstream base image
# (ghcr.io/bitcoinknotscash/umbrel-xbtc) died with the GitHub org (now 403), so we rebase
# on our OWN last-good published image, which carries that scaffolding plus the v0.2.2 Cash
# binary — then overlay the newer binary on top. After the first GitLab build publishes a
# v0.2.3 image, future versions can rebase on THAT (registry.gitlab.com/...) to drop the
# remaining GHCR/GitHub dependency entirely.

ARG BASE=ghcr.io/freshmeatz/umbrel-xbtc-cash:v0.2.2-xbtc
ARG XBTC_RELEASE=v0.2.3-xbtc
# sha256 of xbtc-${XBTC_RELEASE}-linux64.tar.gz from the release's published SHA256SUMS
# (https://xbtcash.org/downloads/). MUST be updated together with XBTC_RELEASE.
#   v0.2.3-xbtc: 4e4665bad5608628e458fdd6c22970221e25d18e1ff19162b33566cb52d3f9f3
ARG XBTC_SHA256=4e4665bad5608628e458fdd6c22970221e25d18e1ff19162b33566cb52d3f9f3

# v0.2.3's bitcoind is built with GCC 13 and needs GLIBCXX_3.4.32, newer than the libstdc++
# the node:20-bookworm base ships (it was fine for v0.2.2). gcc:13-bookworm provides that
# runtime, built for the SAME (bookworm) glibc, so it drops in without a glibc upgrade.
FROM gcc:13-bookworm AS cxx

FROM ${BASE}
ARG XBTC_RELEASE
ARG XBTC_SHA256

# Overlay the newer libstdc++ from the gcc:13 stage over the base's older one, then relink.
COPY --from=cxx /usr/local/lib64/libstdc++.so.6.0.32 /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.32
RUN set -eux; \
    ln -sf libstdc++.so.6.0.32 /usr/lib/x86_64-linux-gnu/libstdc++.so.6; \
    ldconfig
# (The newer libstdc++ is exercised by the `bitcoind -version` check in the next step, which
#  is what failed with "GLIBCXX_3.4.32 not found" before this overlay.)

# curl stays (blocknotify uses it). Pull the Cash binaries, VERIFY the checksum against the
# upstream release's published SHA256SUMS, install over the base ones, and fail the build if
# the result is not actually the "Knots Cash" daemon.
#
# The upstream binary host (https://xbtcash.org/downloads/) is behind Cloudflare, which 403s
# datacenter/CI IPs, so CI can't fetch it directly. We mirror the EXACT verified bytes as a
# GitHub release asset on this repo (reachable from GitHub and GitLab runners); the checksum
# below is the upstream SHA256SUMS value, re-checked here, so the mirror is not trusted blindly.
RUN set -eux; \
    url="https://github.com/freshmeatz/bitcoinknotscash-umbrel/releases/download/bin-${XBTC_RELEASE}/xbtc-${XBTC_RELEASE}-linux64.tar.gz"; \
    curl -fsSL -o /tmp/xbtc.tar.gz "$url"; \
    echo "${XBTC_SHA256}  /tmp/xbtc.tar.gz" | sha256sum -c -; \
    mkdir -p /tmp/xbtc-extract; \
    tar -xzf /tmp/xbtc.tar.gz -C /tmp/xbtc-extract; \
    bd="$(find /tmp/xbtc-extract -type f -name bitcoind | head -1)"; \
    bc="$(find /tmp/xbtc-extract -type f -name bitcoin-cli | head -1)"; \
    install -m 0755 "$bd" /usr/local/bin/bitcoind; \
    install -m 0755 "$bc" /usr/local/bin/bitcoin-cli; \
    rm -rf /tmp/xbtc.tar.gz /tmp/xbtc-extract; \
    bitcoind -version | head -1; \
    bitcoind -version | head -1 | grep -qi "Knots Cash"
