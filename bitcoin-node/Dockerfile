# Bitcoin Core (MIT), offizielles Release-Binary von bitcoincore.org. Die Pruefsummen in versions.env wurden im GitHub-Lauf aus den Dateien berechnet
# und mit der SHA256SUMS des Releases verglichen (die GPG-Signatur der SHA256SUMS wurde NICHT geprueft).
# Auf dem Raspberry Pi 5 NOCH NICHT geprueft (der Messlauf prueft Bibliotheken und Segmentausrichtung des aarch64-Binaries).
# URL und SHA256 sind PFLICHT-Build-Argumente (siehe bitcoin-node/versions.env). Falsche Pruefsumme = Abbruch.
FROM debian:bookworm-slim

ARG TARGETARCH
ARG BTC_URL_AMD64
ARG BTC_URL_ARM64
ARG BTC_SHA256_AMD64
ARG BTC_SHA256_ARM64

RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends ca-certificates curl tini openssl libatomic1; \
    case "${TARGETARCH}" in \
      amd64) url="${BTC_URL_AMD64}"; sum="${BTC_SHA256_AMD64}" ;; \
      arm64) url="${BTC_URL_ARM64}"; sum="${BTC_SHA256_ARM64}" ;; \
      *) echo "Unsupported TARGETARCH=${TARGETARCH}" >&2; exit 1 ;; \
    esac; \
    test -n "${url}" && test -n "${sum}"; \
    curl -fsSL "${url}" -o /tmp/btc.tgz; \
    echo "${sum}  /tmp/btc.tgz" | sha256sum -c -; \
    mkdir -p /opt/btc; \
    tar -xzf /tmp/btc.tgz -C /opt/btc; \
    rm -f /tmp/btc.tgz; \
    for b in bitcoind bitcoin-cli; do \
      p="$(find /opt/btc -type f -name "$b" | head -n 1)"; \
      test -n "$p"; \
      ln -sf "$p" "/usr/local/bin/$b"; \
    done; \
    (ldd /usr/local/bin/bitcoind | grep -i "not found" && exit 1 || true); \
    apt-get purge -y curl; apt-get autoremove -y; \
    rm -rf /var/lib/apt/lists/*

# Gleiche UID/GID in allen Containern, damit /secrets (0600) gemeinsam lesbar ist.
RUN groupadd -g 1500 btc && useradd -u 1500 -g 1500 -m btc \
    && mkdir -p /data /secrets && chown 1500:1500 /data /secrets

COPY --chmod=0755 entrypoint.sh /usr/local/bin/entrypoint.sh
COPY --chmod=0755 healthcheck.sh /usr/local/bin/healthcheck.sh

USER btc
VOLUME ["/data", "/secrets"]
# P2P 8333 (Mainnet). RPC 8332 wird NIE veroeffentlicht.
EXPOSE 8333
HEALTHCHECK --interval=60s --timeout=20s --start-period=600s --retries=5 CMD ["/usr/local/bin/healthcheck.sh"]
ENTRYPOINT ["/usr/bin/tini", "--", "/usr/local/bin/entrypoint.sh"]
