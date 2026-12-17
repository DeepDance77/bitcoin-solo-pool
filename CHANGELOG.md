# Änderungen

## 0.1.4
- Die Einstellungen zeigen ganz oben die **laufende Version** (auch in `/api/settings` und `/api/health` als `version`), damit man nach einem Update sieht, ob die neue Version wirklich läuft.
- **Fehler behoben: Die Einstellungen „Datenbank-Cache“, „Maximale Verbindungen“ und „Speicher begrenzen“ wurden nur gespeichert und nie an die Node weitergegeben.** Jetzt schreibt der Pool sie in `node-tuning.env`, die die Node beim Start liest (nur Werte, die vom Standard abweichen). Sie wirken nach einem Neustart der App; liest die Node die Datei vor dem Pool, braucht es einen zweiten Neustart. Nicht mit einer echten Node getestet.
- „Speicher begrenzen“ heißt jetzt **„Prune-Modus (Speicher begrenzen)“**, mit klarerem Hilfetext.

## 0.1.3
- Korrektur in der Spendenzeile (Projekt-Reiter): Die erste Adresse war fälschlich mit „BTC“ beschriftet, ist aber eine Bitcoin-Cash-Adresse; die Beschriftung lautet jetzt „BCH“. Die Bitcoin-Adresse (`bc1q…`) war schon richtig. Keine weitere Änderung.

## 0.1.2
- Das Logo oben rechts im Dashboard ist jetzt dasselbe Icon wie im App Store und als Tab-Symbol (Münze mit Spitzhacken, eigene Farbe je Coin). Keine Funktionsänderung.

## 0.1.1
- Neues Icon je Coin (Farbverlauf, eigene Farbe); Tab-Symbol des Dashboards ist jetzt dasselbe wie das Icon im App Store. Keine Funktionsänderung.

## 0.1.0
Erste Version des Bitcoin Solo Pools. Der Pool-Kern (Segwit-Coinbase mit Witness-Commitment) stammt aus dem DigiByte Solo Pool, die Oberfläche aus den anderen Solo Pools.
- Node: **Bitcoin Core 32.1** (offizielles Release-Binary von bitcoincore.org, MIT; amd64 und arm64; SHA256 gegen die SHA256SUMS des Releases geprüft, GPG-Signatur nicht). P2P 8333 (Host 8335), RPC 8332 (intern).
- Stratum V1, SHA256d. Pool-Ports: Dashboard 8785, Stratum 9881.
- Blockvorlage mit `rules: ["segwit"]` (ohne die Regel antwortet die Node mit Fehler -8), Coinbase mit Auszahlung **und** Witness-Commitment. Keine Pflichtausgaben an Dritte (gemessen im Regtest).
- 8 Nachkommastellen (1 BTC = 100.000.000 Satoshi).
- Adressen: Base58 `1…` (P2PKH), `3…` (P2SH), Bech32 `bc1q…` (P2WPKH/P2WSH), Test `tb1…`/`m…`/`n…`/`2…`, Regtest `bcrt1…`. Taproot (`bc1p`) wird abgelehnt. Adressen anderer Coins werden abgelehnt. Regtest-Adressen an der Node gemessen, die übrigen gegen Testvektoren geprüft.
- Dashboard: Kopf „DeepDance Bitcoin Solo Node“, SHA-256-Hinweis, Projekt-Reiter, Spendenzeile, zweisprachig (DE/EN).
- Geprüft: Python- und Frontend-Tests sowie Browser-Tests im CI; **im GitHub-Lauf gegen die echte Node Bitcoin Core 32.1 im Regtest** fand der Pool 3 Blöcke, die die Node annahm (Workflow „Regtest gegen echte Node“). **Nicht geprüft:** Mainnet-Blockbau, Raspberry Pi 5, Umbrel/5tratumOS, echter Blockfund mit einem Miner, Reife nach 100 Blöcken auf Mainnet.
