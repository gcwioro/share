# share

Öffentliche Download-Quelle für das Sprachpaket meines Dreame-Saugroboters.
Home Assistant lädt `lang.tar.gz` direkt von hier auf den Roboter.
Gebaut werden die Pakete im Repo `voicepacks_dreame` (lokal `H:\projects\voicepacks_dreame`, Ordner `packs/`).

> Das Repo ist **öffentlich**: Jedes hochgeladene Paket ist für alle abrufbar.

## Aktuell live

| Datei | Paket | Stand | MD5 | Bytes |
|---|---|---|---|---|
| `lang.tar.gz` | `thorsten-hoch-deutsch.csvde_DE-thorsten-high` (Thorsten/Piper + XTTS, 193 Clips) | 2026-03-10 | `e139bb5957842bb950a1af841be95a99` | 17077452 |
| `elevenlabs-helmut-x50-teil.tar.gz` | `elevenlabs-helmut` mit X50-Ergänzung, 615 Clips (19 X50-Ansagen fehlen noch) | 2026-12-23 | `96619bd0501693c0bc671f57092167b0` | 53014197 |

Am Roboter installiert: `elevenlabs-helmut-x50-teil.tar.gz` mit `lang_id: HX` (Commit `c97a7bce627318b1b8fe7ae5cbc112c750ecbd58`), funktioniert.

`elevenlabs-paula-v3` ist noch nicht hochgeladen. Für ein Paket unter eigenem Namen steht dessen Dateiname in der URL statt `lang.tar.gz`.

## Neues Paket ausrollen

1. Paket kopieren (Bash):
   ```bash
   cp /h/projects/voicepacks_dreame/packs/elevenlabs-paula-v3.tar.gz /h/projects/share/lang.tar.gz
   ```
2. MD5 und Größe neu berechnen: `bash buildmd5.sh` und dann `cat md5sums.txt`.
   Die erste Zeile enthält den MD5, die zweite die Bytes.
3. Committen und pushen:
   ```bash
   git add lang.tar.gz md5sums.txt
   git commit -m "Update lang pack: elevenlabs-paula-v3"
   git push
   git rev-parse HEAD   # Commit-SHA für die URL
   ```
4. Die Tabelle „Aktuell live“ oben aktualisieren.
5. In Home Assistant unter Entwicklerwerkzeuge → Aktionen aufrufen:
   ```yaml
   action: dreame_vacuum.vacuum_install_voice_pack
   target:
     entity_id: vacuum.<roboter>
   data:
     lang_id: PA
     url: https://raw.githubusercontent.com/gcwioro/share/<commit-sha>/lang.tar.gz
     md5: <md5 aus md5sums.txt>
     size: <bytes aus md5sums.txt>
   ```

Nimm in der URL die Commit-SHA und nicht `main`.
`raw.githubusercontent.com` speichert Dateien einige Minuten zwischen.
Mit `main` kann der Roboter deshalb noch das alte Paket laden, und dann schlägt die MD5-Prüfung fehl.
Als `lang_id` einen eigenen Code wählen, keinen offiziellen wie `DE` oder `EN`.
