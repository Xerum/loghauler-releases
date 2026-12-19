# LogHauler

Routenplaner für angenommene Hauling- und Lieferverträge in **Star Citizen**. LogHauler liest das `Game.log`
mit, ergänzt fehlende Abholorte per Windows-Texterkennung aus Ingame-Screenshots und berechnet die beste
Reihenfolge der Stopps unter Berücksichtigung deines Laderaums. Die Oberfläche läuft im Browser.

**[⬇ Neueste Version herunterladen](../../releases/latest)** (`LogHauler.exe`, ~42 MB, .NET ist enthalten)

## Start

1. `LogHauler.exe` in einen eigenen Ordner legen (daneben wird `data\` angelegt).
2. Doppelklicken, der Browser öffnet http://localhost:8765/.
3. Kapazität (SCU) eintragen und im Spiel Verträge annehmen. Sie erscheinen automatisch.

Voraussetzungen: Windows 10/11 (64 Bit), sonst nichts zu installieren. Beim ersten Start wird Internet für die Ortsdaten
(UEX) gebraucht.

Windows SmartScreen warnt eventuell, weil die Exe nicht signiert ist: „Weitere Informationen“ → „Trotzdem ausführen“.

Optionen (z. B. über eine Verknüpfung): `-Root "E:\StarCitizen\LIVE"` falls das Spiel nicht gefunden wird,
`-NoAutoShot`, `-NoScmdb`, `-Port 8766`, `-NoBrowser`, `-RefreshUex`. Ausführliche Anleitung: `LIESMICH.txt` im Release.

## Blueprints auf scmdb.net automatisch abhaken

LogHauler meldet erhaltene Blueprints an die geöffnete Seite [scmdb.net](https://scmdb.net) (Protokoll des SCMDB Log Watchers,
der dann nicht zusätzlich laufen darf). Einmalig dort anmelden und unter „Watcher“ „Enable Watcher“ einschalten; fragt der
Browser nach dem Zugriff auf das lokale Netzwerk, zulassen. Blueprints der letzten 14 Tage werden nachgetragen. Übersetzte oder
durch Mods (z. B. StarStrings) geänderte Namen übersetzt LogHauler zurück. Der Tab „SCMDB“ zeigt Status und Liste.

## Live-Daten aus dem Spiel (optional, ab Star Citizen 5.0)

LogHauler kann die offizielle Telemetry API des Spiels lesen: Die Route startet an deinem Standort, dazu kommen nächster
Stopp, Ankunftszeit beim Quantumsprung und der Laderaum deines Schiffs als Vorschlag.

1. Im Spiel unter Optionen → Comms, FOIP, VR & Head Tracking „Game Telemetry“ auf „Yes“ stellen und die Passphrase kopieren.
2. Auf der LogHauler-Seite oben „📡 Live“ öffnen, einfügen und „Verbinden“ klicken.

Bleibt die Anzeige auf „wartet“, die Option im Spiel einmal aus- und wieder einschalten. Das Spiel liefert nur den gerade
getrackten Auftrag und nicht alle Ziele; die Verträge kommen deshalb weiter aus dem `Game.log` und den Screenshots.

**Datenschutz:** Die Live-Daten bleiben auf deinem PC und werden auch im Sync nicht geteilt. Die Passphrase liegt verschlüsselt in
`data\telemetry.key`, Sprünge und Auftragsdaten als Notiz in `data\jumps.jsonl` und `data\contracts.jsonl`. „Ausschalten“ löscht
die Passphrase, die Notizen kannst du jederzeit löschen.

## Was das Tool macht und was nicht

- Liest nur das `Game.log` samt `logbackups`, neue Screenshots, `user.cfg` und die Sprachdateien des Spiels (auch aus der `Data.p4k`) und, wenn eingerichtet, die Telemetry API. Kein Zugriff auf den Spielspeicher, nichts
  wird ins Spiel eingespeist.
- Drückt direkt nach dem Annehmen eines Vertrags mit fehlenden Abholorten einmal „Druck“ (Screenshot im Spiel),
  nur wenn Star Citizen im Vordergrund ist. Abschalten mit `-NoAutoShot`.
- Die Texterkennung läuft lokal über Windows. Netzwerk: UEX-API (Ortsdaten) und, nur im Sync-Modus,
  ntfy.sh (Ende-zu-Ende verschlüsselt).

## Sync (gemeinsam fliegen)

Einer wählt „Host“ und sagt den Code an, die anderen wählen „Client“ und sehen Verträge und Route des Hosts.
Alle brauchen dieselbe Version.

---
Fragen, Fehler, Datenschutz: [Issues](../../issues) (öffentlich, also bitte keine Passphrase oder andere private Daten).

Unabhängiges, kostenloses Fanprojekt, weder unterstützt noch empfohlen von Cloud Imperium Games oder Roberts Space Industries.
Lizenztexte: `LIZENZEN.txt` im Release.
