# Messung der Bitcoin-Node (Bitcoin Core 32.1)

Gemessen im GitHub-Actions-Lauf (Workflows „Probe“ und „Regtest gegen echte Node“ im Repository), mit dem offiziellen Release von bitcoincore.org.

| Punkt | Messwert |
|---|---|
| Quelle | `bitcoincore.org/bin/bitcoin-core-32.1/` |
| Pakete | `bitcoin-32.1-x86_64-linux-gnu.tar.gz` (SHA256 `61545c17…b044963`), `…-aarch64-linux-gnu.tar.gz` (`7ed37c73…3e1922`), beide gleich der SHA256SUMS des Releases; GPG-Signatur nicht geprüft |
| Programme | `bin/bitcoind`, `bin/bitcoin-cli`, `bin/bitcoin`; `libexec/bitcoin-node` |
| `getblocktemplate` | nur mit `{"rules":["segwit"]}` (sonst Fehler -8); zwei verbundene Nodes nötig (sonst -9) |
| Vorlage | `rules` `["csv","!segwit","taproot"]`, `default_witness_commitment`, `coinbasevalue` 5000000000 im Regtest, keine Pflichtausgaben |
| Coinbase | Transaktionsversion 2, Locktime Höhe-1, Sequence 0xfffffffe; Auszahlung + OP_RETURN-Witness-Commitment |
| Adressen Regtest | `bcrt1…`, `m…`/`n…`/`2…`; Testnet4 `tb1…` |
| aarch64-Binary | kein jemalloc; LOAD-Ausrichtung 64 KB; glibc 2.30 |

**Nicht gemessen:** Mainnet-Blockbau, Verhalten auf dem Raspberry Pi, Größe und Sync-Dauer der Mainnet-Kette (grob 700–800 GB, nur Schätzung), arm64-Start.
