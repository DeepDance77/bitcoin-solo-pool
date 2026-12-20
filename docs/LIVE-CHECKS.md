# Live-Prüfungen (nur mit echter Bitcoin-Node auf Mainnet möglich)

Die Mining-Funktion ist **nicht als produktionsreif freigegeben**.

Reihenfolge nach dem Start der Node (synchron):
1. `scripts/gbt_dump.py`: zeigt die rohe Blockvorlage und ob der Pool sie versteht. **Ausgabe schicken**, falls etwas nicht passt.
2. `scripts/mainnet_proposal_check.py --address <deine Adresse>`: baut einen Block mit Nonce 0 und lässt die Node prüfen (nichts wird eingereicht). Erwartung „GÜLTIG"; die Gegenproben müssen abgelehnt werden.
3. Miner anschließen; Shares prüfen.

Aufruf auf dem Pi: `curl -s https://raw.githubusercontent.com/<OWNER>/bitcoin-solo-pool/main/scripts/<skript>.py | docker exec -i <web-container> python - [--address <adresse>]`

| Offen | Status |
|---|---|
| Vorlagenform, Coinbase (Auszahlung + Witness-Commitment), Blockannahme | **im Regtest gegen die echte Node Bitcoin Core 32.1 geprüft** (3 Blöcke, GitHub-Lauf); Mainnet ungeprüft |
| Adress-Präfixe | Regtest `bcrt1…` an der Node gemessen; Mainnet-/Testnet-Formate (`1…`, `3…`, `bc1q…`, `tb1…`) sind Standard, am Pool gegen Testvektoren geprüft; Taproot (`bc1p`) wird abgelehnt |
| Alte Base58-Adressen | Versionsbytes ungemessen (die Node erzeugt keine) |
| Docker-Build, amd64 und arm64 | im GitHub-Lauf; Image-Start auf dem Pi ungetestet |
| Binary startet in `debian:bookworm-slim` (amd64) | geprüft (alle Bibliotheken gefunden) |
| Start des arm64-Binaries auf dem Pi 5 | ungetestet (kein jemalloc, 64-KB-Ausrichtung, spricht dafür) |
| Reife 100 | ungeprüft |
| Echter Blockfund | nicht erfolgt |
| Faster Blocks / spätere Netz-Upgrades | nicht berücksichtigt; ein Update des Pools kann nötig werden |

## Im Mainnet gemeldet (Betreiber, Stand 2026-12-20)
- [x] Node synchronisiert, Miner angebunden, Pool bekommt Jobs und nimmt Shares an. Quelle: Meldung des Betreibers im Chat („alles erledigt und grün“), **ohne Logs, Messwerte oder Fotos**; von uns nicht nachgeprüft.
- **Kein Blockfund** gemeldet. Ein Dauertest (mehrere Tage, Neustarts, Node im Rückstand) ist nicht belegt. Der Pool bleibt **nicht produktionsreif freigegeben**.
