# LogHauler

Routenplaner für angenommene Hauling- und Lieferverträge in **Star Citizen**. LogHauler liest das `Game.log`
mit, ergänzt fehlende Abholorte per Windows-Texterkennung aus Ingame-Screenshots und berechnet die beste
Reihenfolge der Stopps unter Berücksichtigung deines Laderaums. Die Oberfläche läuft im Browser.

**[⬇ Neueste Version herunterladen](../../releases/latest)** (`LogHauler.exe`, ~100 KB)

## Start

1. `LogHauler.exe` in einen eigenen Ordner legen (daneben wird `data\` angelegt).
2. Doppelklicken, der Browser öffnet http://localhost:8765/.
3. Kapazität (SCU) eintragen und im Spiel Verträge annehmen. Sie erscheinen automatisch.

Voraussetzungen: Windows 10/11, sonst nichts zu installieren. Beim ersten Start wird Internet für die Ortsdaten
(UEX) gebraucht.

Windows SmartScreen warnt eventuell, weil die Exe nicht signiert ist: „Weitere Informationen“ → „Trotzdem ausführen“.

Optionen (z. B. über eine Verknüpfung): `-Root "E:\StarCitizen\LIVE"` falls das Spiel nicht gefunden wird,
`-NoAutoShot`, `-Port 8766`, `-NoBrowser`, `-RefreshUex`. Ausführliche Anleitung: `LIESMICH.txt` im Release.

## Was das Tool macht und was nicht

- Liest nur das `Game.log` und neue Screenshots im Spielordner. Kein Zugriff auf den Spielspeicher, nichts
  wird ins Spiel eingespeist.
- Drückt direkt nach dem Annehmen eines Vertrags mit fehlenden Abholorten einmal „Druck“ (Screenshot im Spiel),
  nur wenn Star Citizen im Vordergrund ist. Abschalten mit `-NoAutoShot`.
- Die Texterkennung läuft lokal über Windows. Netzwerk: UEX-API (Ortsdaten) und, nur im Sync-Modus,
  ntfy.sh (Ende-zu-Ende verschlüsselt).

## Sync (gemeinsam fliegen)

Einer wählt „Host“ und sagt den Code an, die anderen wählen „Client“ und sehen Verträge und Route des Hosts.
Alle brauchen dieselbe Version.

---
Fan-Projekt, nicht verbunden mit Cloud Imperium Games oder Roberts Space Industries.
