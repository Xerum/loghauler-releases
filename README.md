# LogHauler

Routenplaner für angenommene Hauling- und Lieferverträge in **Star Citizen**. LogHauler liest das `Game.log`
mit, ergänzt fehlende Abholorte per Windows-Texterkennung aus Ingame-Screenshots und berechnet die beste
Reihenfolge der Stopps unter Berücksichtigung deines Laderaums. LogHauler öffnet ein eigenes Windows-Fenster.

**[⬇ Neueste Version herunterladen](../../releases/latest)** (`LogHauler.exe`, ca. 57 MB, .NET ist enthalten)

Unter **Hauling → Angebot prüfen** vergleichst du die Route mit und ohne neuen Auftrag. Stell Start und Kapazität ein,
aktiviere die Meldungen unter **Cockpit → Overlay** und drücke im Angebot bei sichtbarem „Accept Offer“ einmal **Druck**.
Die Farbe zeigt, wie viel dir die zusätzliche Flug- und Ladezeit einbringt. Grün bedeutet, dass du dein Stundenziel erreichst,
Gelb mindestens 80 % und Rot weniger. Weiß weist auf fehlende Angaben oder eine unklare Zusatzzeit hin.
Prüfe die erkannten Werte vor der Annahme. Du kannst sie korrigieren und erneut vergleichen.

Unter **Hauling → 3D-Frachtraum** siehst du einen Beladevorschlag für jeden Halt, als drehbare 3D-Ansicht mit den Frachtkisten aus dem Spiel.
Bug, Heck, Backbord und Steuerbord sind schematisch beschriftet. Die Farben zeigen die Lieferziele. Die Frachtraster stammen aus dem Spiel, Kistengrößen und Positionen sind geschätzt.

Zum Ausprobieren ohne Aufträge zeigt **Hauling → Vorschau** zwei Beispielaufträge mit Route, Karte und Frachtraum.

## Navigation

- **Cockpit** enthält Übersicht, Marker und Overlay.
- **Hauling** und **Mining** erreichst du direkt, die Einträge darunter springen zum passenden Abschnitt.
- **Fortschritt** bündelt Ruf, Blueprints und Herstellung.
- **System** enthält „Hilfe & Sicherung“ mit Schnellzugriffen, Updates und Handbuch, die Sprachdatei und SCMDB.

Ein Rechtsklick auf Stationen, Marker und Blueprints öffnet ein Menü mit passenden Aktionen, zum Beispiel „Auf Karte zentrieren“,
„Als Routenstart verwenden“ oder „Aufträge suchen“.

## Start

1. `LogHauler.exe` in einen eigenen Ordner legen (daneben wird `data\` angelegt).
2. Doppelklicken, um das Hauptfenster zu öffnen.
3. Im Tab „Hauling“ die Kapazität (SCU) eintragen und im Spiel Verträge annehmen. Sie erscheinen automatisch. Das Handbuch findest du unter **System → Hilfe & Sicherung**.

Voraussetzungen: Windows 10/11 (64 Bit) mit Microsoft Edge WebView2 Runtime für das Desktop-Fenster. Orte, Entfernungen, Frachtraum, Aufträge, Erze und
Rezepte liest LogHauler aus dem installierten Spiel.

Hauptfenster, Feed und Navigation merken sich ihre Größe und ob sie maximiert waren. Das Hauptfenster zu schließen beendet den zugehörigen Dienst. Mit `-NoBrowser` läuft LogHauler im Infobereich. Ohne WebView2 öffnet sich die Browseransicht. Das Desktop-Fenster nutzt ein eigenes Profil. Im Browser gespeicherte Einstellungen und Listen bleiben dort unter http://localhost:8765/ verfügbar, solange LogHauler läuft.

Windows SmartScreen warnt eventuell, weil die Exe nicht signiert ist: „Weitere Informationen“ → „Trotzdem ausführen“.

Optionen (z. B. über eine Verknüpfung): `-Root "E:\StarCitizen\LIVE"` falls das Spiel nicht gefunden wird,
`-NoAutoShot`, `-NoScmdb`, `-NoRep`, `-NoLang`, `-NoUpdate`, `-Port 8766`, `-NoBrowser`, `-RefreshData`. Ausführliche Anleitung: `LIESMICH.txt` im Release.

## Updates

Ab v0.9.0 meldet LogHauler neue Versionen selbst: Oben auf der Seite erscheint „Update auf v…“. Ein Klick lädt die Version von hier,
vergleicht die Prüfsumme, tauscht die Exe aus und startet LogHauler neu. Unter **System → Hilfe & Sicherung** lässt sich das auch automatisch
einschalten, dann nur, solange Star Citizen nicht läuft. Geprüft wird beim Start und alle sechs Stunden.

## Sprache / Language

Die Oberfläche gibt es auf Deutsch und Englisch, umschaltbar oben rechts unter „Anzeige“. Beim ersten Start richtet sie sich nach Windows.

The interface is available in German and English: “Anzeige” at the top right → “Sprache / Language”. At the first start it follows Windows. English manual: `MANUAL.txt` in the release.

## Sicherung

Unter **System → Hilfe & Sicherung** speichert „Sicherung speichern“ Blueprint-Liste, Ruf, Kontostände, Korrekturen und Einstellungen in eine Zip-Datei.
„Sicherung einspielen“ holt sie zurück, auch auf einem anderen PC. Nicht enthalten sind Telemetry-Passphrase, Sync-Code und Sprachdatei.

## Blueprints auf scmdb.net automatisch abhaken

LogHauler meldet erhaltene Blueprints an die geöffnete Seite [scmdb.net](https://scmdb.net) (Protokoll des SCMDB Log Watchers,
der dann nicht zusätzlich laufen darf). Einmalig dort anmelden und unter „Watcher“ „Enable Watcher“ einschalten; fragt der
Browser nach dem Zugriff auf das lokale Netzwerk, zulassen. Blueprints der letzten 14 Tage werden nachgetragen. Übersetzte oder
durch Mods (z. B. StarStrings) geänderte Namen übersetzt LogHauler zurück. Nach der ersten Verbindung zeigt
die Kopfzeile, wie viele Blueprints noch offen sind. Ein Klick darauf öffnet den Tab „SCMDB“ mit der Liste.

## Ladefolge

Die Route schätzt neben der Flugzeit auch die Abfertigung: 3 Minuten je Halt plus 15 Sekunden pro ein- oder ausgeladener Kiste.

Die Hauling-Route nummeriert die Ladung an jedem Abholort. Verstaue Lieferungen für spätere Stopps zuerst und halte
die nächsten Lieferungen zugänglich. Die Zahl hinter # bezeichnet den Entladestopp.

## Cockpit-Übersicht

Unter **Filter** kombinierst du zehn Ereignisarten oder wählst mit **Nur** eine einzelne aus. Deine Auswahl bleibt gespeichert.
Suche nach Spielern, Schiffen, Aufträgen oder Blueprints und grenze die Treffer mit **Von** und **Bis** nach Ortszeit ein.
Beim Neuladen werden Suche und Zeitraum zurückgesetzt. Die Sitzungswerte bleiben unverändert.

Der Feed meldet deinen Tod und den Verlust eigener oder von dir gesteuerter Fahrzeuge. Er kennzeichnet deine Abschüsse.
**Fremde Abschüsse** sind standardmäßig sichtbar und lassen sich ausblenden. Ursache und Verursacher stehen dabei,
wenn das Spiel sie für das Fahrzeug meldet. Wer deinen Charakter getötet hat, lässt sich daraus nicht ableiten.

„Einstellungen“ → „Speichern unter“ legt ein eigenes Dashboard-Profil an. „Automatisches Layout“ wählt anhand von Auftrag, Schiff und Route
zwischen Allgemein, Kampf, Mining und Hauling. Zu den Fluginstrumenten gehören Kompass, Höhenmesser und Vertikalgeschwindigkeit.
Optionale Signaltöne melden neue Blueprints, Auftragsabschlüsse und die Annäherung an ein Navigationsziel unter 1 km.

Die Karte neben den Ereignissen zeigt mit Live-Daten beim Quantum-Sprung die Strecke und bei Ankunft die Umgebung.
Die Sternenkarte ist dreidimensional: Ziehen dreht, Ziehen mit der rechten Maustaste verschiebt, das Mausrad zoomt. „Draufsicht“ zeigt sie von oben.
Schiffe, Stationen und Asteroiden zeigt LogHauler, soweit vorhanden, mit den Modellen aus deinen Spieldateien. „Auto-Zoom“ schaltet die Automatik wieder ein.
Du kannst die Karte ausblenden, auf volle Breite vergrößern oder das Dashboard im Vollbild öffnen.
Die Kartenbreite änderst du durch Ziehen an der Trennlinie zwischen Karte und Ereignissen. Ein Doppelklick setzt sie zurück.
Schriftgrößen und kompakte Bedienelemente lassen sich pro Profil einstellen.
Unter „Einstellungen“ → „Module“ kannst du die Karte rechts anordnen und Fluginstrumente, Quantumsprung, verfolgten Auftrag und Standortdiagnose einblenden, sortieren und skalieren.
Die Diagnose zeigt die letzte Tasteneingabe, das Alter der Koordinaten und mögliche Fehler bei der Abfrage.

Über **Marker** navigierst du zu Jumptown, Raven’s Roost, Paradise Cove und Echo Island oder öffnest sie auf dem Globus.
Die Liste zeigt zu jedem Ziel den nächsten Orbitmarker und die geschätzte Entfernung.

Auf dem **3D-Globus** kannst du Planeten und Monde drehen, zoomen und Navigationsziele auswählen.
LogHauler liest die Oberflächen lokal aus deinen Spieldaten. „Auto“ wechselt mit Live-Daten zwischen Sternenkarte und Globus.
„Messen“ schätzt Strecke und Flugzeit zwischen zwei Punkten. Die Orbitmarker OM-1 bis OM-6 und die Zeiten für
Sonnenaufgang und Sonnenuntergang sind Näherungen.
Zum Ausrichten eines rotierenden Planeten nutze `/showlocation` an einem bekannten Ort auf der Oberfläche.
Die Flugspur zeigt Positionsabfragen in Grün, geschätzte Wege in Orange und Verbindungen zwischen bekannten Orten in Blau.
Stationen, Krankenbetten und Flugspur lassen sich unter „Ebenen“ einzeln einblenden. Die Entfernung zum nächsten
Krankenbett auf Nyx I bezieht sich auf dein letztes `/showlocation`.

Die Ereignisse sind ein Log mit dem Neuesten oben: abgeschlossene Aufträge mit Lohn, Dauer, Ruf und Aufstiegen, dazu erhaltene
Blueprints. Neues erscheint erst groß als Popup und wandert dann ins Log. Erhaltene Blueprints stehen direkt in der
Missionsmeldung, wenn Empfangszeit und mögliche Belohnungen zum Auftrag passen. Eine Zeile darüber zeigt die Werte der Sitzung
(Aufträge, Ruf und Lohn pro Stunde), aufgeklappt auch, was je Fraktion bis zum nächsten Rang fehlt.
„Eigenes Fenster“ öffnet ein kleines Fenster, das über dem randlos laufenden Spiel bleibt.

Mit eingerichteten Live-Daten (siehe unten) kommt der echte Kontostand dazu. Daran erkennt LogHauler auch, ob der Lohn in einer
Gruppe geteilt oder bei einer Teillieferung gekürzt wurde, und rechnet den Ruf entsprechend.

## Ruf-Anzeige

Der Tab „Ruf“ zeigt Stufe und Ruf je Fraktion und wie viel bis zur nächsten Stufe fehlt. Die Fraktionen sind nach Typ gruppiert, ein Klick auf die Überschrift klappt eine Gruppe auf oder zu. Das Spiel gibt den Rufstand nicht
heraus, deshalb rechnet LogHauler ihn mit:

1. Startwert: in der mobiGlas „REP“ öffnen, eine Fraktion anklicken, kurz warten, bis die Balken stehen, und „Druck“ drücken.
   LogHauler liest Stufe und Balken aus dem Screenshot. Das geht nacheinander mit beliebig vielen Fraktionen.
2. Danach zählt jeder abgeschlossene Auftrag aus dem `Game.log` dazu. Ein neuer Screenshot gleicht jederzeit wieder ab.

Die Werte sind geschätzt, weil der Balken nur auf etwa 1–2 % genau lesbar ist. Die Erkennung braucht die englische
Spieloberfläche und ist bisher nur mit 3440x1440 getestet; sonst lassen sich Stufe und Balken von Hand eintragen. Rufwerte und
Stufen stammen aus deinen Spieldateien.

## Blueprint-Farming

Die Fortschrittsbalken zeigen, wie viele Blueprints du je Kategorie besitzt. Öffne eine Kategorie und klicke auf einen
fehlenden Blueprint, um direkt nach passenden Aufträgen zu suchen.

Im Tab „Blueprints“ findest du Aufträge für fehlende Blueprints. Suche nach Blueprint, Auftrag oder Fraktion und sortiere nach
fehlenden Blueprints, Anteil passender Varianten oder Lohn. Die Anzahl der Varianten sagt nichts über die Dropchance aus.
Nach der Annahme zeigt die Cockpit-Übersicht die möglichen Belohnungen der konkreten Variante.

## Eigene Blueprint-Liste

Der Tab „Blueprints“ führt eine Liste aller Blueprints, die du hast, und zeigt bei jedem Eintrag die Herkunft: Log, SCMDB oder von Hand.
Die Etiketten lassen sich per Klick setzen und wegnehmen.
Neue Blueprints kommen beim Spielen dazu, alte Logs werden beim Start gelesen. Was in keinem Log steht, ergänzt der Import von
scmdb.net (dort im Profil „Export JSON“). Einträge lassen sich aus dem Katalog der Spieldaten hinzufügen, entfernen und zurückholen.

Die **Materialliste** im selben Tab zählt zusammen, was du zum Herstellen brauchst, und zeigt, wo es die Erze gibt. Was du schon hast, trägst du selbst ein.

## Mining

Unter **Mining → Raffinerie** kannst du Ertrag, Kosten und Restzeit eintragen oder den letzten Spiel-Screenshot einlesen.
Wähle bei mehreren Aufträgen die passende Spalte des englischen Terminals. Prüfe die Mengen aus **Yield** im Bildausschnitt
und ergänze fehlende Werte. 100 cSCU entsprechen 1 SCU. Speichere den Auftrag vor dem Wechsel zur nächsten Spalte.
Das Overlay kann dich an fertige Aufträge erinnern. Bei ausgeschaltetem Sync
kannst du die Abholung in deine Route übernehmen. Die Materialliste zeigt erwartete Erträge getrennt vom Bestand.

Der Tab „Mining“ nennt zum Scanwert das Erz und die Zahl der Steine und zeigt, wo es welches Erz gibt. Edelsteine für den Abbau von Hand oder mit dem
Fahrzeug haben alle denselben Scanwert und lassen sich nicht unterscheiden.

Der optionale **RS-Scanner** liest den Scanwert im Scanmodus direkt vom Bildschirm und zeigt die passenden Erze unter Mining, im Overlay und auf Wunsch im Feed.
Du legst per Taste einmal pro Schiff und Auflösung fest, wo die Ziffern stehen. Wunschliste und fehlende Blueprint-Materialien werden hervorgehoben.
Die Automatik braucht Live-Daten, ein einzelner Scan geht auch per Taste. Die Erkennung kann Fehler machen.

Mit **Abbaugebiete finden** in der Materialliste siehst du bis zu fünf Gebiete für die Materialien, die dir noch fehlen.
Du kannst nach der Zahl der gesuchten Materialien oder nach der Luftlinie von deinem Standort über das Gebiet zur nächsten
Raffinerie im selben System sortieren. Klick auf ein Gebiet, um den Scanner darauf einzustellen. Er markiert gesuchte Erze
und Begleitstoffe grün.

## Sprachdatei mit Blueprint-Markierung

Im Tab „Sprachdatei“ wählst du zwischen zwei Quellen. Beide verwenden englische Spieltexte und markieren auf Wunsch deine Blueprints:

- **LogHauler** baut die Datei auf deinem PC aus den Originaltexten des Spiels, ohne Download. Aufträge zeigen Auszahlung, Ruf,
  Wartezeit und mögliche Blueprints, Schiffskomponenten Klasse, Größe und Grad.
- **MrKraken · StarStrings** lädt [StarStrings](https://github.com/MrKraken/StarStrings) von MrKraken direkt vom GitHub-Release des Projekts und
  ergänzt Texte, die nach einem Patch noch fehlen. Auf Wunsch fallen die internen Auftragsnamen („Debug Names“) am Ende der Beschreibungen weg.

Eine Vorschau zeigt die gewählten Optionen an einem Beispielauftrag. Erst der Button darunter übernimmt sie.

`[BP 4]` im Auftragstitel heißt: 4 fehlen. Ohne Markierung hast du alle. `[BP 4]*` heißt, dass nur manche Varianten des Auftrags Blueprints geben können.
In den Blueprint-Listen steht `[x]` vor denen, die du hast. Was du hast, kommt aus dem Tab „Blueprints“.
Neue Blueprints, Spielpatches und neue StarStrings-Versionen werden automatisch übernommen (abschaltbar). Zu sehen ist das nach einem
Neustart des Spiels. „Sprachdatei entfernen“ stellt den vorherigen Zustand wieder her.
Die Hauptleiste meldet, wenn die Datei nicht aktuell ist oder das Spiel neu gestartet werden muss. Auf Wunsch schreibt LogHauler
offene Markierungen erst beim Beenden von Star Citizen oder LogHauler.

## Live-Daten aus dem Spiel (optional, ab Star Citizen 5.0)

LogHauler kann die offizielle Telemetry API des Spiels lesen: Die Route startet an deinem Standort, dazu kommen nächster
Stopp, Ankunftszeit beim Quantumsprung und der Laderaum deines Schiffs als Vorschlag.

1. Im Spiel unter Optionen → Comms, FOIP, VR & Head Tracking „Game Telemetry“ auf „Yes“ stellen und die Passphrase kopieren.
2. System → Spielintegration öffnen oder oben auf „Live“ klicken, einfügen und „Verbinden“ klicken.

Bleibt die Anzeige auf „Spiel sendet nichts“, die Option im Spiel einmal aus- und wieder einschalten. Das Spiel liefert nur den gerade
getrackten Auftrag und nicht alle Ziele; die Verträge kommen deshalb weiter aus dem `Game.log` und den Screenshots.

**Datenschutz:** Die Live-Daten bleiben auf deinem PC und werden auch im Sync nicht geteilt. Die Passphrase liegt verschlüsselt in
`data\telemetry.key`, Sprünge und Auftragsdaten als Notiz in `data\jumps.jsonl` und `data\contracts.jsonl`, Kontostände in `data\money.jsonl`. „Ausschalten“ löscht
die Passphrase, die Notizen kannst du jederzeit löschen.

## Karte, Marker und Overlay

Der Tab „Hauling“ zeigt die Route auf einer Karte. Im Tab „Marker“ speicherst du Stellen im Spiel und findest deine Leiche wieder: Drück im Spiel die
Standort-Taste (Einfg), LogHauler kennt dann deine Position. Stirbst du, entsteht der Todesmarker von selbst; die Taste am Boden liegend speichert die genaue Stelle.

„Navigieren“ blendet im Spiel einen Pfeil und die Entfernung ein. Das Overlay ist ein eigenes, durchsichtiges Fenster über dem Spiel, Klicks gehen hindurch,
am Spiel selbst wird nichts verändert. Der Pfeil braucht die Live-Daten und ein Schiff in Bodennähe, das Spiel muss randlos (Borderless) laufen. Auf Wunsch
meldet das Overlay auch angenommene und abgeschlossene Aufträge, Ruf und neue Blueprints und zeigt Schiffsstatus, Quantumsprung und den nächsten Stopp.
Welche Anzeigen erscheinen, wo sie stehen und wie groß sie sind, dazu Akzentfarbe und Deckkraft, stellst du unter „Cockpit“ → „Overlay“ ein.
Die Sprungleiste zeigt Ziel, Tempo und Restzeit, weitere Werte schaltest du unter „Quantum-Optionen“ zu. Die QT-Reichweite ist eine Schätzung aus
Füllstand, Tankgröße und Verbrauch des Antriebs. Bei „Serie“ rechnet LogHauler mit dem serienmäßigen Antrieb, nach Umbauten kann der Wert abweichen.

„Code kopieren“ macht aus einem Marker einen kurzen Text, den jemand anderes in sein LogHauler einfügen kann. Der Tab zeigt auch die nächsten Krankenhäuser und Kliniken und auf Nyx I die Außenposten mit Krankenbett.

Die Positionen bleiben auf deinem PC (`data\locate.json`), außer du gibst selbst einen Code weiter.

## Was das Tool macht und was nicht

- Liest nur das `Game.log` samt `logbackups`, neue Screenshots, `user.cfg` die Sprachdateien des Spiels, die Spieldaten in der `Data.p4k` und, wenn eingerichtet, die Telemetry API. Kein Zugriff auf den Spielspeicher.
- Liest mit eingeschaltetem RS-Scanner (anfangs aus) alle 500 ms den von dir gewählten Bildausschnitt, nur wenn Star Citizen im Vordergrund ist.
  Beim Festlegen des Bereichs entsteht ein Standbild des Spielfensters. Alle Bilder bleiben im Arbeitsspeicher und werden nicht gespeichert.
- Schreibt nur dann in den Spielordner, wenn du im Tab „Sprachdatei“ eine Sprachdatei erstellst oder installierst, danach auch zum Aktualisieren: die Sprachdatei
  `data\Localization\english\global.ini` und `g_language` in der `user.cfg`.
- Drückt direkt nach dem Annehmen eines Vertrags mit fehlenden Abholorten einmal „Druck“ (Screenshot im Spiel),
  nur wenn Star Citizen im Vordergrund ist. Abschalten mit `-NoAutoShot`.
- Hält W gedrückt, wenn **du** Auto-Walk unter „System → Spielintegration“ eingerichtet hast (anfangs aus) und die gewählte Taste drückst. Ein zweiter Druck, W, S, Esc,
  Enter, Tab oder ein Fensterwechsel beendet das. Live-Daten spielen dabei keine Rolle. Ob CIG solche Hilfen erlaubt, ist nicht geklärt, Nutzung auf eigenes Risiko.
- Schickt `/showlocation` in den Spielchat, wenn **du** die Standort-Taste (Einfg) drückst, nur wenn Star Citizen im Vordergrund ist. Solange das Spiel
  läuft, werden kurze Texte in der Zwischenablage auf Koordinaten geprüft, alles andere wird ignoriert. Abschalten unter „System → Spielintegration“ → „Standort aktualisieren“ → „Aus“.
- Die Texterkennung läuft lokal über Windows. Netzwerk: GitHub (StarStrings, neue LogHauler-Versionen) und, nur im Sync-Modus,
  ntfy.sh (Ende-zu-Ende verschlüsselt).

## Sync (gemeinsam fliegen)

Einer wählt „Host“ und sagt den Code an, die anderen wählen „Client“ und sehen Verträge und Route des Hosts.
Alle brauchen dieselbe Version.

---
Fragen, Fehler, Datenschutz: [Issues](../../issues) (öffentlich, also bitte keine Passphrase oder andere private Daten).

Unabhängiges, kostenloses Fanprojekt, weder unterstützt noch empfohlen von Cloud Imperium Games oder Roberts Space Industries.
Lizenztexte: `LIZENZEN.txt` im Release.
