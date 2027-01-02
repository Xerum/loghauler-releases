# Changelog

Alle Versionen von LogHauler, die neueste oben.

## v0.56.0 – 02.01.2027

- **Mining → Raffinerie → Letzten Screenshot lesen** trennt jetzt die Aufträge am englischen Terminal. Wähle einen Auftrag und prüfe Materialien und Erträge am vergrößerten Bildausschnitt. Speichere jeden Auftrag vor dem Wechsel zum nächsten.
- Du kannst SCU oder cSCU eingeben. Beim Speichern rechnet LogHauler 100 cSCU in 1 SCU um. Es liest die Spalte Yield und weist auf fehlende Mengen oder Abweichungen von einer erkannten Endsumme hin.
- Bei Setup speicherst du beim Bestätigen im Spiel. Bei Processing zählt die Restzeit ab dem Screenshot. Completed erscheint als abholbereit.
- In der Desktop-App und mit drei veröffentlichten Terminal-Screenshots geprüft. Kleine Zahlen und verdeckte Zeilen können fehlen oder falsch erkannt werden. Der Import ist im laufenden Spiel noch ungeprüft.

## v0.55.0 – 02.01.2027

- **Hauling → Angebot prüfen** vergleicht deine Route mit und ohne neuen Auftrag. Stell Start und Kapazität ein, aktiviere unter **Cockpit → Overlay** die Meldungen und drücke **Druck**, wenn **Accept Offer** sichtbar ist. Der angezeigte Stundenlohn bezieht sich auf die zusätzliche Zeit für das Angebot.
- Das Ziel liegt anfangs bei 120.000 aUEC/h. Grün bedeutet, dass du dein Ziel erreichst, Gelb mindestens 80 % und Rot weniger. Weiß erscheint, wenn Angaben fehlen oder sich die Zusatzzeit nicht schätzen lässt. Du kannst die Werte korrigieren und erneut vergleichen. Ob du annimmst, entscheidest du selbst.
- **Mining → Raffinerie** zeigt Ertrag, Kosten und Restzeit. Trag einen Auftrag ein oder lies den letzten Spiel-Screenshot ein. Das Overlay kann dich bei Ablauf des Timers benachrichtigen. Bei ausgeschaltetem Sync kannst du die Abholung in deine Route aufnehmen. Die Materialliste zeigt erwartete Erträge getrennt vom Bestand.
- In der Desktop-App und mit zwei echten Hauling-Screenshots geprüft. Die Raffinerie-Erkennung wurde nur mit Beispielbildern getestet. Die neuen Overlay-Meldungen sind im Spiel noch ungeprüft.

## v0.54.0 – 31.12.2026

- **Fortschritt → Ruf** ist jetzt nach Typ gruppiert, zum Beispiel Gilde oder Kopfgeldjagd. Ein Klick auf die Gruppenüberschrift klappt die Gruppe auf oder zu, **Alle aufklappen** und **Alle zuklappen** gelten für alle. Jede Überschrift zeigt die Anzahl der Einträge.
- Einträge ohne Typ stehen am Ende unter **Allgemeiner Ruf**. Diese Gruppe ist anfangs zugeklappt.
- In schmalen Fenstern lässt sich die Tabelle seitlich verschieben.
- Mit echten Auftragsdaten in breiter und schmaler Ansicht geprüft. Nach einem Neustart merkt sich LogHauler zugeklappte Gruppen nicht.

## v0.53.0 – 31.12.2026

- Unter **System → Spielintegration** stehen jetzt alle Tastenkürzel, auch die beiden des RS-Scanners. **Tastenkürzel bearbeiten** unter **Mining** führt dorthin. Deine Tasten bleiben erhalten.
- Jedes Kürzel zeigt die aktuelle Taste, daneben **Ändern** und **Aus**. Die Standort-Taste heißt dort jetzt **Standort aktualisieren** und erklärt, was sie macht.
- Ist deine Passphrase gespeichert, zeigt LogHauler das an, auch wenn das Spiel aus ist. Das Eingabefeld erscheint erst nach einem Klick auf **Passphrase ändern**. Klappt das Speichern nicht, siehst du eine Meldung.
- In der Desktop-App geprüft. Im laufenden Spiel noch ungetestet.

## v0.52.0 – 31.12.2026

- Neue Seite **System → Spielintegration**: Live-Verbindung zum Spiel, Routenstart, Auto-Walk und Standort-Taste haben jetzt eine eigene Seite statt eines kleinen Menüs. Ein Klick auf **Live** oben öffnet sie. Deine Einstellungen bleiben erhalten.
- Das Festlegen der Auto-Walk-Taste endet, sobald du den Tab wechselst.
- In der Desktop-App geprüft. Im laufenden Spiel noch ungetestet.

## v0.51.0 – 30.12.2026

- Hauptfenster, Feed und Navigation merken sich ihre Größe und ob sie maximiert waren.
- Der Standardstil und das RSI-Theme sind jetzt eins. Wer RSI eingestellt hatte, landet automatisch bei **Standard**.
- **Overlay**: Alle Anzeigen sind kompakter. Die Sprungleiste zeigt Ziel, Tempo und Restzeit, der Geschwindigkeitsgraph entfällt. Unter **Cockpit → Overlay → Quantum-Optionen** wählst du, was zusätzlich erscheint, zum Beispiel Fortschrittsbalken, Reststrecke, Antrieb oder Schiffsmodell.
- Schiffsstatus und Sprungleiste zeigen eine geschätzte QT-Reichweite. Sie ergibt sich aus Füllstand, Tankgröße und dem Verbrauch des Antriebs aus deinen Spieldateien. Solange dein Antrieb weder eingestellt noch erkannt ist, rechnet LogHauler mit dem serienmäßigen und zeigt **Serie** an.
- Der Mining-Scan zeigt ein einzelnes Erz mit Symbol. Ein Fragezeichen heißt, dass auch andere Erze möglich sind. Diese stehen unter **Mining**.
- Auftragsmeldungen zeigen den Ruf je Fraktion in einer eigenen Zeile und heben neue Blueprints hervor. Zuwachs am Höchstrang entfällt. Aufstiege und der fehlende Ruf bis zum nächsten Rang stehen nicht mehr im Overlay.
- In der Desktop-App samt Neustarts geprüft. Im laufenden Spiel noch ungetestet, die Reichweite wurde nicht mit einem echten Flug verglichen.

## v0.50.0 – 30.12.2026

- Unter **Cockpit → Übersicht → Filter** kannst du zehn Ereignisarten kombinieren oder mit **Nur** eine einzelne anzeigen. Deine Auswahl bleibt gespeichert.
- Suche nach Spielern, Schiffen, Aufträgen oder Blueprints und grenze die Treffer nach Datum und Ortszeit ein. Beim Neuladen werden Suche und Zeitraum zurückgesetzt. Die Sitzungswerte bleiben unverändert.
- In der Desktop-App mit zwei Fenstergrößen geprüft. Im laufenden Spiel noch ungetestet.

## v0.49.0 – 30.12.2026

- **Cockpit → Übersicht** meldet deinen Tod und den Verlust eigener oder von dir gesteuerter Fahrzeuge. Bewusstlosigkeit allein zählt nicht.
- Der Feed kennzeichnet deine Abschüsse. Über **Fremde Abschüsse** kannst du Verluste Dritter ausblenden. Wenn das Spiel Angaben dazu liefert, siehst du die Ursache und wem es die Zerstörung zuschreibt. Wer deinen Charakter getötet hat, lässt sich daraus nicht ableiten.
- Mit gespeicherten Spielprotokollen und in der Desktop-App geprüft. Im laufenden Spiel noch ungetestet.

## v0.48.1 – 30.12.2026

- Alle Tabs sind jetzt gleich breit, zum Beispiel **Ruf** und **Blueprints**. Übersicht mit Karte, Hauling und Overlay nutzen weiter das ganze Fenster. Der Inhalt springt nicht mehr zur Seite, wenn eine Bildlaufleiste erscheint.
- Ausgewählte Knöpfe und Karten sehen überall gleich aus, auch in den Themes RSI, Drake und Origin.

## v0.48.0 – 30.12.2026

- Die Sternenkarte zeigt den **Aaron Halo** und den Ring um **Yela** in ihrer Größe aus deinen Spieldateien. Beim Hineinzoomen erscheinen die Asteroidenfelder an den Lagrange-Punkten. Die einzelnen Brocken sind nur angedeutet.
- Schriftgrößen, Abstände, Rundungen, Karten und Knöpfe folgen jetzt in allen Tabs und Themes denselben Stufen. Rückfragen wie „Dieses Profil löschen?“ erscheinen im Stil von LogHauler.
- **Hauling**: Die Aufträge aktualisieren sich weiter, während du in ein Ortsfeld schreibst, und dein Text bleibt stehen. Ein Klick auf „an Bord“ oder „geliefert“ ist sofort sichtbar. Die Spalten der Route heißen jetzt „Abgeben“ und „Laden“.
- Noch nicht getestet: mit laufendem Spiel und mit Sync zwischen zwei PCs.

## v0.47.0 – 30.12.2026

- **Hauling → Vorschau** zeigt zwei Beispielaufträge mit Route, Karte und 3D-Frachtraum. Deine echte Route und der Sync bleiben dabei aktiv.
- Neues Theme **Dark Unicorn**. **Rainbow** gibt es nicht mehr, wer es nutzte, bekommt das Standard-Theme.
- Die Sternenkarte ist mit hellen Themes besser lesbar. Kartenbeschriftung, Navigation und Hauling-Layout richten sich nach der Schriftgröße.
- Die Symbole der Seitenleiste bleiben beim Einklappen an ihrem Platz, und die Auswahlfelder in den **Routeneinstellungen** zeigen ihren ganzen Text.
- **Sicherheit**: LogHauler blockiert jetzt eingeschleuste Skripte, im Desktop-Fenster und im Browser.
- Diese Änderungen sind im laufenden Spiel noch nicht getestet.

## v0.46.0 – 30.12.2026

- **Weniger Last beim Spielen**: LogHauler braucht weniger Prozessorzeit. Die Quantum-Leiste im Overlay behält fertige Texte und die Geschwindigkeitskurve, statt sie für jedes Bild neu zu zeichnen. Die Animation läuft so flüssig wie bisher.
- **Minimiertes Fenster**: Karten, 3D-Ansichten und Animationen pausieren. Overlay, Töne, Sync und RS-Scanner laufen weiter.
- Die Seite bündelt ihre Anfragen, und die Karte wird pro Aktualisierung nur noch einmal statt zweimal gezeichnet. Der Ruf wird nur neu berechnet, wenn sich daran etwas geändert hat.
- Der **RS-Scanner** braucht keine Rechenzeit mehr, wenn er ausgeschaltet ist.
- **Overlay**: Ein abgeschlossener Auftrag erscheint sofort, sobald die Auszahlung bestätigt ist. Das Schiffsbild für die Quantum-Leiste wird schon beim Einsteigen vorbereitet und ist damit ab Beginn des Sprungs da.
- Diese Änderungen sind im laufenden Spiel und mit einem echten zweiten PC noch nicht getestet.

## v0.45.0 – 30.12.2026

- **Routenplanung**: Die Berechnung läuft jetzt im Hintergrund, die Seite bleibt auch bei langer Rechenzeit bedienbar. Ändern sich Kapazität, Start oder Aufträge, beginnt die Suche sofort neu.
- Bei mehreren Abholungen am selben Ort prüft die Suche jetzt auch, welche Aufträge zusammen in eine Fahrt passen. Das kann Fahrten sparen. Bei vielen Aufträgen bleibt die Route eine Näherung.
- **Abfertigung** ist eine neue Spalte in der Route. LogHauler schätzt 3 Minuten je Halt plus 15 Sekunden pro ein- oder ausgeladener Kiste und rechnet das beim Vergleich der Routen mit. Die Zahl der Kisten richtet sich nach **Max. Kistengröße** im 3D-Frachtraum.
- Die geschätzten Gesamtzeiten sind dadurch oft länger als bisher, und die Reihenfolge der Stopps kann sich ändern.
- Die Seite stellt weniger Anfragen an LogHauler und zeichnet die Aufträge nur neu, wenn sich daran etwas geändert hat.
- Die neue Routenplanung ist im laufenden Spiel noch nicht getestet.

## v0.44.0 – 29.12.2026

- **Sprachdatei**: Der Tab führt jetzt kurz durch die Einrichtung. Wähle **LogHauler** oder **MrKraken · StarStrings**, stelle die Optionen ein und prüfe sie an einem Beispielauftrag. Erst der Button unter der Vorschau ändert etwas. Schlägt das Erstellen oder Laden fehl, bleiben deine bisherigen Optionen erhalten.
- Die aktuelle Installation hat einen eigenen Abschnitt, dort liegt auch **Sprachdatei entfernen**.
- **3D-Frachtraum**: Bug, Heck, Backbord und Steuerbord sind jetzt beschriftet und drehen sich mit. In der Draufsicht liegt der Bug oben. Die Ausrichtung ist schematisch und kann bei quer eingebauten Rastern abweichen.
- **Auto-Walk** geht jetzt auch mit **Alt + W**. Es startet, sobald beide Tasten losgelassen sind.
- **SCMDB**: Ein Button öffnet die Seite, die Schritte für die erste Verbindung stehen im Tab. **Alles noch einmal übertragen** liegt jetzt unter **Fehlen Häkchen auf SCMDB?** und bestätigt den Klick.
- Alt + W ist im laufenden Spiel noch nicht getestet.

## v0.43.0 – 29.12.2026

- Neu: **RS-Scanner** unter **Mining**, anfangs aus. LogHauler liest im Scanmodus den RS-Wert vom Bildschirm und nennt die passenden Erze mit der Zahl der Steine. Lege eine Taste für **Scanbereich festlegen** fest, drücke sie im Spiel und ziehe einen Rahmen um die Ziffern, einmal pro Schiff und Auflösung.
- Der Scanner liest mit Live-Daten automatisch oder per Taste mit **Einmal scannen**. Im Mining-Modus pausiert er. Die Texterkennung läuft lokal über Windows, die Bilder bleiben im Arbeitsspeicher. Nötig sind das Desktop-Fenster und Star Citizen im randlosen Modus.
- Auf Wunsch erscheinen Scans im Overlay (Modul **Mining-Scans**) und im Feed. Eine Erz-Wunschliste und fehlende Blueprint-Materialien werden hervorgehoben, wahlweise mit Ton bei seltenen oder gesuchten Erzen.
- Erze haben jetzt Symbole. LogHauler erzeugt sie auf deinem PC aus den Modellen und Farben der Spieldateien.
- **Jumptown, Raven's Roost, Paradise Cove und Echo Island**: **Navigieren** geht jetzt direkt aus der Liste und vom 3D-Globus, ohne eigenen Marker. Der Kurs erscheint nach einem `/showlocation` an einem bekannten Ort auf der Oberfläche desselben Planeten oder Mondes.
- Ist das Navigations-Overlay ausgeschaltet, öffnet **Navigieren** die Navigation im eigenen Fenster.
- **Auto-Walk**: Mit **Taste festlegen** wählst du fast jede Einzeltaste oder Maustaste 3 bis 5. Deine bisherige Taste bleibt erhalten.
- Der Scanner ist im laufenden Spiel noch nicht getestet. Erkennung und Zuordnung können falsch sein.

## v0.42.0 – 29.12.2026

- Neu: **Auto-Walk**, anfangs aus. Unter **Live** wählst du eine Taste (F1 bis F12, Ziffernblock, Maus 4 oder 5). Einmal drücken hält W, erneut drücken lässt W los. Auch W, S, Esc, Enter, Tab oder ein Fensterwechsel beenden ihn. Eine kleine Anzeige unten in der Mitte zeigt, dass er aktiv ist.
- Auto-Walk reagiert nur auf deine Tasten und nutzt keine Live-Daten, prüft also nicht, ob du zu Fuß bist. Ob CIG solche Hilfen erlaubt, ist nicht geklärt. Nutzung auf eigenes Risiko.
- Overlay: Die Quantum-Leiste ist jetzt eisblau statt gold. Beim Sprung ziehen Lichtspuren am Schiff vorbei. Auch die Vorschau unter **Cockpit → Overlay** zeigt die Animation. Bei ausgeschalteten Animationen steht sie still.

## v0.41.0 – 29.12.2026

- Sprachdatei: In der Hauptleiste steht jetzt **Sprachdatei nicht aktuell**, wenn die Datei neu geschrieben werden sollte, und **Star Citizen neu starten**, wenn das Spiel noch den alten Stand verwendet. Ein Klick darauf öffnet den Tab.
- **System → Sprachdatei** zeigt, wie viele Blueprint-Markierungen in der Datei noch fehlen und wie viele sich seit dem Spielstart geändert haben, dazu die Zeitpunkte des letzten Spielstarts und des letzten Abgleichs. Eine bereits vorhandene Datei muss dafür einmal neu geschrieben werden.
- Neue Option **Offene Markierungen beim Beenden von Star Citizen oder LogHauler schreiben**, anfangs aus. Neue Blueprints werden damit gesammelt nachgetragen, wenn du das Spiel oder LogHauler schließt, auch ohne „Automatisch aktuell halten“.
- Quantum-Leiste im Overlay: Kurze, langsame Sprünge in der Nähe eines Planeten oder Mondes rechnen jetzt mit der niedrigeren Geschwindigkeit und Beschleunigung des Antriebs. LogHauler erkennt sie an Strecke, Restzeit und Tempo, weil das Spiel die Sprungart nicht meldet. Solange das nicht eindeutig ist, erscheint keine Höchstgeschwindigkeit.
- Nach dem Update liest LogHauler die Spieldaten einmal neu ein, das dauert beim ersten Start einen Moment.

## v0.40.0 – 29.12.2026

- Ein Rechtsklick auf eine **Station**, einen **Marker** oder einen **Blueprint** öffnet ein Menü mit passenden Aktionen. Das geht auf der Karte und in den Listen, mit der Tastatur über Umschalt + F10.
- Stationen: **Auf Karte zentrieren** und **Als Routenstart verwenden**. Der zweite Punkt fehlt, solange die Route an deinem Live-Standort beginnt oder du im Sync einem Host folgst.
- Marker: navigieren, eigenes Fenster öffnen, Code kopieren, in der Liste anzeigen und umbenennen. Aktionen, die genaue Koordinaten brauchen, erscheinen nur, wenn der Marker welche hat.
- Blueprints: zur Materialliste hinzufügen und **Aufträge suchen** für alle, die dir noch fehlen. In jedem Menü gibt es außerdem **Namen kopieren**.
- Hinweise erscheinen jetzt im Stil des gewählten Themes, auch auf der Karte und bei Bedienung mit der Tastatur.
- Während Daten geladen werden, zeigen animierte Platzhalter, wo sie erscheinen. Bei ausgeschalteten Animationen stehen sie still.

## v0.39.0 – 29.12.2026

- Der Feed heißt jetzt **Übersicht** und ist weiterhin die erste Seite unter **Cockpit**. Die bisherige Übersicht unter System heißt **Hilfe & Sicherung**. **SCMDB** ist von Fortschritt zu **System** umgezogen.
- **Hauling** und **Mining** haben in der Navigation Einträge, die zu einem Abschnitt springen, etwa Route, Aufträge oder 3D-Frachtraum. **Fortschritt → Herstellung** führt direkt zur Materialliste.
- **Hauling** zeigt über der Route eine Karte mit dem nächsten Halt: Flugzeit, was du ablädst und lädst und wie voll der Frachtraum danach ist.
- Ladesymbole, Layout und Rechenzeit sind von **Anzeige** zu den **Routeneinstellungen** unter Hauling umgezogen. Eine geänderte Rechenzeit berechnet die Route jetzt sofort neu.
- Cockpit: Profil, Module, Signaltöne und automatisches Layout liegen gesammelt unter **Einstellungen**, **Kompakt** schaltest du direkt um. **Standard wiederherstellen** setzt ein mitgeliefertes Profil zurück. Stationen, Krankenbetten und Flugspur findest du unter **Ebenen**.
- **Neu zählen** lässt sich zehn Sekunden lang rückgängig machen und löscht die Flugspur nicht mehr mit. Dafür gibt es im selben Menü **•••** den eigenen Punkt **Flugspur löschen**.
- Die Kartenknöpfe **3D** und **2D** heißen jetzt **Perspektive** und **Draufsicht**, der aktive ist hervorgehoben.

## v0.38.0 – 29.12.2026

- **Hauling → Frachtraum** zeigt jetzt echte Frachtkisten in 3D, mit den Modellen aus deinen Spieldateien. Ziehen dreht die Ansicht, Ziehen mit Umschalt oder der rechten Maustaste verschiebt sie, das Mausrad zoomt. **Draufsicht** und **Ansicht zurücksetzen** stellen den Blickwinkel ein. Wählst du ein Ziel, verschwindet die übrige Fracht und die Ansicht wechselt zu einem Raster mit dieser Lieferung. Die Liste folgt der Entladereihenfolge.
- Overlay: Der Quantumsprung ist jetzt eine breite Leiste mit Restzeit, Reststrecke, Geschwindigkeit, Beschleunigung, Flugphase und Geschwindigkeitskurve. Geschwindigkeit und Beschleunigung werden aus den Live-Daten berechnet.
- Die Leiste erkennt den Quantumantrieb nach mindestens zwei abgeschlossenen Sprüngen mit passenden Messwerten. Ein „~“ kennzeichnet erkannte Werte. Sind die Messwerte nicht eindeutig, erscheint kein Name.
- Die Quantum-Leiste hat eine eigene Position und Größe, unabhängig vom Schiffsstatus. Sie startet oberhalb der Bildschirmmitte, prüfe die Position unter **Cockpit → Overlay**.
- Nach dem Update liest LogHauler die Spieldaten einmal neu ein, das dauert beim ersten Start einen Moment.

## v0.37.0 – 28.12.2026

- Fast alle Schiffe zeigen jetzt ein Modell aus deinen Spieldateien statt der schematischen Form. Neu sind 67 Rümpfe, darunter Centaurus, Asgard, Vanguard, Reclaimer, Hammerhead, Prospector, MOLE, RAFT, 400i und 600i. Du siehst sie im Schiffsstatus, in der drehbaren Ansicht, auf der Karte und im Overlay.
- Centaurus und Asgard erscheinen mit Triebwerken, Türmen und weiteren Anbauteilen der Standardausstattung. Bei den anderen neuen Modellen siehst du nur den Rumpf, dort können Teile fehlen.

## v0.36.0 – 28.12.2026

- Die Sternenkarte ist jetzt dreidimensional, im Feed und unter Hauling: Ziehen dreht die Ansicht, Ziehen mit der rechten Maustaste (oder Umschalt) verschiebt sie, das Mausrad zoomt. **3D** setzt den Blickwinkel zurück, **2D** zeigt die Draufsicht.
- Planeten und Monde erscheinen auf der Karte mit ihrer Oberfläche, Stationen und Asteroiden als 3D-Modelle. Ein Klick auf eine Station oder einen Asteroiden zoomt heran.
- Für viele Schiffe und Fahrzeuge zeigt LogHauler jetzt das Modell aus deinen Spieldateien: im Schiffsstatus, in der drehbaren Ansicht, auf der Karte und im Overlay. Varianten teilen sich teils einen Rumpf. Schiffe ohne passendes Modell, etwa Centaurus, bleiben schematisch.
- Overlay: Schiffsstatus und Quantumsprung zeigen das Schiff jetzt als leuchtendes Hologramm mit den Schilden ringsum. Beide Anzeigen sind etwas größer als bisher, prüfe bei Bedarf die Position unter **Cockpit → Overlay**.
- Sprachdatei aus Spieldaten: Die Auftragsbeschreibung listet Auszahlung und Ruf kompakter, sortiert nach der Zahl der Rufbelohnungen. Die Datei wird mit „Automatisch aktuell halten“ von selbst erneuert.
- Behoben: In den Belohnungslisten der Sprachdatei erschienen Pfeile im Spiel als Kästchen. Mit StarStrings gilt das, sobald die Datei neu geschrieben wird. Änderungen siehst du nach einem Neustart des Spiels.

## v0.35.0 – 28.12.2026

- Neu unter **System → Sprachdatei**: **Aus Spieldaten erstellen** baut die Sprachdatei auf deinem PC aus den englischen Originaltexten des Spiels, ohne Download. Aufträge zeigen damit Auszahlung, Ruf, Wartezeit und mögliche Blueprints, Schiffskomponenten Klasse, Größe und Grad.
- Mit „Automatisch aktuell halten“ wird die erstellte Datei nach einem Spielpatch erneuert und neue Blueprints werden markiert. Eine installierte StarStrings-Datei bleibt aktiv, bis du wechselst. Änderungen siehst du nach einem Neustart des Spiels.
- StarStrings: Titel mit mehreren Rufwerten zeigen jetzt die Spanne, der Blueprint-Hinweis steht davor. In der Beschreibung steht, welche Auszahlung zu welchem Ruf gehört. `[BP]*` bedeutet, dass nur manche Varianten einen Blueprint geben können.
- StarStrings: Auftragstitel, die nur in von CIG als unfertig markierten Aufträgen vorkommen, zeigen jetzt ebenfalls die Zahl fehlender Blueprints.

## v0.34.0 – 28.12.2026

- Drei neue Themes unter **Anzeige**: **RSI**, **Drake** und **Origin**.
- Overlay: Für jede Anzeige stellst du Akzentfarbe und Deckkraft (10 bis 100 %) ein. Schiffsstatus und Quantumsprung haben eigene Farben und eine eigene Deckkraft, teilen sich aber weiter Position und Größe.
- Meldungen im Overlay werden jetzt sanft ein- und ausgeblendet. Abschalten kannst du das unter **Cockpit → Overlay**.
- Linienicons ersetzen die Emojis in der Hauptleiste, auf den Karten und in den Listen. Die Auswahl „Emoji“ für Laden und Entladen heißt jetzt „Linienicons“.
- Die Balken in den Feed-Modulen gleiten zu neuen Werten. Sind die Animationen ausgeschaltet, steht auch die Bewegung im Overlay still.

## v0.33.0 – 28.12.2026

- Der Status der Live-Daten (**📡 Live**) steht jetzt in der Hauptleiste und ist in jedem Tab zu sehen, nicht mehr nur unter Hauling. Passphrase, Standort-Taste und Routenstart findest du im selben Menü wie bisher.
- Das Overlay im Spiel hat einen eigenen Tab: **Cockpit → Overlay**. Er ersetzt die Einstellungen unter **⚙ Anzeige**. Änderungen gelten nach einem Klick auf „Speichern“, „Alle ausschalten“ schaltet jede Anzeige ab.
- Die Kartenbreite im Feed änderst du durch Ziehen an der Trennlinie zwischen Karte und Ereignissen. Ein Doppelklick setzt sie zurück. Das ersetzt den Regler in der Leiste.

## v0.32.0 – 28.12.2026

- Das Overlay im Spiel richtest du jetzt selbst ein: Unter **⚙ Anzeige → Overlay einrichten** wählst du die Anzeigen aus, ziehst sie an ihren Platz und stellst die Größe einzeln von 70 bis 150 % ein. Eine Vorschau zeigt Beispiele.
- Neue Anzeigen im Overlay, anfangs ausgeschaltet: **Schiffsstatus** mit Schilden je Seite, Zustand und Treibstoff, **Quantumsprung** mit Ziel, Restzeit und Fortschritt sowie **Nächster Stopp** mit den Mengen zum Laden und Entladen.
- Schiffsstatus und Quantumsprung brauchen Live-Daten. Für den nächsten Stopp und das Schiffsbild muss das Hauptfenster von LogHauler offen bleiben.

## v0.31.0 – 28.12.2026

- Nach der ersten Watcher-Verbindung zeigt die Kopfzeile sofort, wie viele Blueprints für scmdb.net noch offen sind. Ein Klick auf den Status zeigt, welche es sind. Das ersetzt den Hinweis, der erst nach einer Woche erschien.
- Die Option, scmdb.net beim Start von LogHauler mit zu öffnen, entfällt. Öffne die Seite im Tab **SCMDB**, wenn etwas offen ist.
- Blueprints fügst du jetzt aus einem Katalog der Spielrezepte und Auftragsbelohnungen hinzu. So landen keine Tippfehler mehr in deiner Liste. Der SCMDB-Import überspringt unbekannte Namen und lässt dann alle bisherigen Haken stehen.

## v0.30.0 – 28.12.2026

- Die Sprungzeiten stammen jetzt aus deinen eigenen Sprüngen. Mit Live-Telemetrie lernt LogHauler sie pro Schiffstyp und nutzt sie im Hauling und auf der Sternenkarte. Dafür sind zwei passende Sprünge nötig. Bis dahin, ohne Live-Verbindung und als Sync-Host gilt der gewählte Antrieb. Die Messwerte bleiben auf deinem PC.
- Neues Feed-Modul **Schiffsstatus**: Schilde je Seite, Gesamtzustand, Wasserstoff und Quantentreibstoff rund um ein schematisches Modell deines Schiffs. Ein Klick auf das Modell öffnet eine 3D-Ansicht zum Drehen und Zoomen.
- Beim Quantensprung zeigt die Sternenkarte dein Schiff in Richtung Ziel. Die 118 Schiffsformen sind vereinfachte Zeichnungen, keine Modelle aus dem Spiel.

## v0.29.1 – 28.12.2026

- Behoben: Beim Start des Desktop-Fensters konnte der Fehler 0x8000000E erscheinen.

## v0.29.0 – 27.12.2026

- LogHauler öffnet ein eigenes Windows-Fenster mit einklappbarer Navigation, animiertem Feed, fließendem Kartenzoom und separaten Fenstern für Feed und Marker. Animationen lassen sich abschalten.
- Schließe das Hauptfenster, um LogHauler zu beenden. Mit `-NoBrowser` läuft es wie bisher im Infobereich. Fehlt die Microsoft Edge WebView2 Runtime, öffnet sich die Browseransicht.
- Der Ordner `data` bleibt erhalten. Das Desktop-Fenster verwendet ein eigenes Browserprofil. Rein im Browser gespeicherte Einstellungen und Listen bleiben im bisherigen Browser unter http://localhost:8765/ verfügbar, solange LogHauler läuft.

## v0.28.1 – 27.12.2026

- Im Feed stehen erhaltene Blueprints direkt in der Missionsmeldung und im Verlauf. Auch ein bereits sichtbares Popup wird ergänzt. LogHauler vergleicht den Empfangszeitpunkt mit dem Missionsende und prüft die möglichen Belohnungen. Ohne passenden Auftrag bleibt die Meldung separat.
- Der Regler für die Kartenbreite steht jetzt oben in der Feed-Werkzeugleiste. Beim Ziehen ändert sich nur die Prozentanzeige. Die Karte passt sich beim Loslassen an.

## v0.28.0 – 27.12.2026

- Die neun Ansichten sind jetzt in fünf Bereiche gegliedert. Unter **Cockpit** findest du Feed und Marker, unter **Fortschritt** Ruf, Blueprints und SCMDB. **System** enthält Übersicht und Sprachdatei. Hauling und Mining bleiben direkt erreichbar.
- Beim Wechsel zwischen Bereichen öffnet sich die zuletzt besuchte Ansicht des jeweiligen Bereichs. Unter **System → Übersicht** gibt es Schnellzugriffe und ein aufklappbares Handbuch.
- Das neue Standarddesign hat türkise Akzente und eigene Symbole. Die Navigation und die Kartenwerkzeuge passen sich der Fensterbreite an.
- Hauling misst jetzt die Breite der Routenansicht korrekt, damit Route und Aufträge auf breiten Bildschirmen nebeneinander erscheinen.

## v0.27.0 – 27.12.2026

- Unter „Marker“ findest du Jumptown, Raven’s Roost, Paradise Cove und Echo Island mit dem nächsten OM und der geschätzten Entfernung. Ein Klick öffnet das Ziel auf dem 3D-Globus.
- „Hauling“ zeigt einen drehbaren Beladevorschlag je Halt. Die Frachtraster stammen aus deinen Spieldaten. Kistengrößen und Positionen sind geschätzt. Klicke auf ein Ziel, um seine Fracht hervorzuheben.
- Im Feed kannst du Schriftgrößen je Profil anpassen, die Bedienelemente kompakter darstellen und die Karte auf die volle Breite vergrößern.

## v0.26.0 – 27.12.2026

- Der 3D-Globus lädt die Oberflächen von 29 Planeten und Monden lokal aus den Spieldaten. „Auto“ wechselt mit Live-Daten zwischen Sternenkarte und Globus.
- „Tag und Nacht“ zeigt die geschätzte Beleuchtung und den nächsten Sonnenaufgang oder Sonnenuntergang am Ziel. Nutze dafür auf rotierenden Himmelskörpern `/showlocation` an einem bekannten Ort.
- Blende OM-1 bis OM-6 mit geschätzten Entfernungen ein. Mit „Messen“ kannst du zwei Punkte anklicken und Strecke und Flugzeit abschätzen.
- Im Feed gibt es einen grafischen Kompass, Höhenmesser und eine Anzeige der Vertikalgeschwindigkeit. Speichere eigene Profile oder lass das Layout automatisch zwischen Kampf, Mining, Hauling und Allgemein wechseln.
- Unter „Signaltöne“ kannst du Hinweise für neue Blueprints, abgeschlossene Aufträge und die Annäherung an ein Navigationsziel einschalten.
- Der Tab „Blueprints“ zeigt deinen Fortschritt je Kategorie. Ein Klick auf einen fehlenden Blueprint sucht passende Aufträge.
- Beim Hauling zeigt die Ladefolge, welche Fracht zuerst ins Schiff sollte. Die Nummer hinter # bezeichnet den Entladestopp.

## v0.25.0 – 27.12.2026

- Im Feed kannst du den 3D-Globus drehen, zoomen und Ziele für die Navigation auswählen. Zum Ausrichten eines rotierenden Planeten brauchst du eine Positionsabfrage an einem bekannten Ort auf der Oberfläche.
- Unter „Module“ kannst du Fluginstrumente, Quantumsprung, verfolgten Auftrag und Standortdiagnose einblenden, sortieren und skalieren. Die Karte lässt sich rechts oder links anordnen.
- Die Flugspur zeigt Positionsabfragen in Grün, geschätzte Abschnitte in Orange und Verbindungen zwischen bekannten Orten in Blau.
- „Blueprint-Farming“ schlägt Aufträge für fehlende Blueprints vor. Der Anteil passender Auftragsvarianten sagt nichts über die Dropchance aus.
- Die Standortdiagnose zeigt die letzte Eingabe und das Alter der Koordinaten. Sie unterscheidet Probleme mit dem Spielfokus, der Zwischenablage und ausbleibenden Antworten auf `/showlocation`.

## v0.24.0 – 27.12.2026

- Der Feed zeigt Karte und Auftragsverlauf nebeneinander. Du kannst die Kartenbreite ändern, die Karte ausblenden oder das Dashboard im Vollbild öffnen. Das kleine Feed-Fenster bleibt kompakt
- Mit Live-Daten zeigt der Auto-Zoom beim Quantum-Sprung die Strecke und bei Ankunft die Umgebung. Ziehen oder Zoomen pausiert die Automatik. Mit „Auto-Zoom“ schaltest du sie wieder ein
- Stationen, Krankenbetten und Flugverlauf lassen sich einzeln einblenden. Der Flugverlauf verbindet erkannte Orte. Die Entfernung zum nächsten Krankenbett auf Nyx I bezieht sich auf dein letztes `/showlocation`
- Die Sitzungsübersicht zeigt zusätzlich neue Blueprints und bei verfügbaren Kontodaten die Änderung des Kontostands

## v0.23.0 – 27.12.2026

- „Abbaugebiete finden“ in der Materialliste zeigt bis zu fünf Gebiete für fehlende Materialien. Sortiere nach der Anzahl gesuchter Materialien oder nach der Strecke über das Gebiet zur nächsten Raffinerie im selben System
- Ein Klick auf das Gebiet stellt den Scanner darauf ein. Gesuchte Erze und Begleitstoffe sind grün markiert
- Wenn mehrere Aufträge zu einem Screenshot passen, kannst du ihn anhand von Dateiname und Orten zuordnen. Bereits zugeordnete Bilder bleiben bei ihrem Auftrag
- Die Oberfläche ist in einzelne Dateien aufgeteilt. Die EXE enthält weiterhin alles

## v0.22.0 – 27.12.2026

- Neu: Krankenbetten in Außenposten auf Nyx I. Der Tab „Marker“ kennt 116 Orte aus deinen Spieldateien. Drück auf Nyx I an einem Außenposten die Standort-Taste, dann stehen dort die nächsten mit Entfernung. „Navigieren“ legt einen Marker an und führt dich hin
- Laut Spieldateien kannst du dort heilen, aber nicht respawnen. Ob dort Gegner sind, weiß LogHauler nicht
- Der Marker kann einige Kilometer danebenliegen, weil LogHauler die Drehung des Planeten aus dem Gebiet deiner letzten Position schätzt
- Noch nicht im laufenden Spiel ausprobiert. Schreibt gern, ob die Betten da sind und wie weit der Marker danebenlag

## v0.21.0 – 27.12.2026

- Neu: Tab „Mining“. Tipp den Wert aus deinem Scan ein, und LogHauler nennt das Erz und die Zahl der Steine. Eine Tabelle zeigt, wo es welches Erz gibt und wie groß sein Anteil dort ist. Beim Abbau von Hand und mit dem Fahrzeug haben alle Edelsteine denselben Scanwert und lassen sich nicht unterscheiden
- Neu: Materialliste im Tab „Blueprints“. Wähl aus, was du herstellen willst und wie oft: LogHauler zählt Material und Zeit zusammen und zeigt, wo es die Erze gibt. Was du schon hast, trägst du selbst ein
- Neu: Marker teilen. „Code kopieren“ im Tab „Marker“ macht aus einem Marker einen kurzen Text, den jemand anderes in sein LogHauler einfügt. Der Code enthält die genaue Position, ihre Uhrzeit und den Namen. Beide PC-Uhren müssen stimmen, weil sich Planeten drehen
- Neu: Der Tab „Marker“ zeigt die nächsten Krankenhäuser und Kliniken. Betten in Schiffen, Außenposten und Bunkern sind nicht dabei
- Lohn, Ruf und Blueprints der Aufträge kommen jetzt aus deinen eigenen Spieldateien statt aus den SCMDB-Daten. Der Download von etwa 14 MB je Patch entfällt, und neue Aufträge sind direkt nach einem Patch bekannt
- Die meisten Löhne rechnet das Spiel mit einer Formel aus, die nicht in den Dateien steht. LogHauler nutzt eine hergeleitete, die in 5.0 bei allen verglichenen Aufträgen stimmte. Ändert CIG sie, können Löhne bis zu einem Update von LogHauler falsch sein
- Noch nicht im laufenden Spiel ausprobiert: Scanwerte, Materialmengen und Codes zwischen zwei PCs. Schreibt gern, ob es bei euch klappt

## v0.20.0 – 27.12.2026

- Overlay: Auch gerade angenommene Aufträge werden gezeigt. Ein violetter Block nennt die Blueprints, die dir noch fehlen und die dieser Auftrag geben kann. Sonst steht da, dass es keinen neuen gibt. Dabei zählt die genaue Variante, nicht nur der Titel
- Overlay: andere Änderungen deines Kontostands. Mehrere schnelle Käufe werden zu einer Meldung mit der Summe. Braucht Live-Daten
- Blueprint-Liste: Die neuesten stehen jetzt oben. Ein Klick auf eine Spaltenüberschrift sortiert nach Name, Herkunft oder Datum, ein weiterer dreht die Reihenfolge um

## v0.19.0 – 27.12.2026

- Neu: Tab „Marker“. Drück im Spiel die Standort-Taste und speichere die Position hier unter einem Namen. Deine Todesmarker stehen in derselben Liste. „Navigieren“ wählt das Ziel, mit einem Klick wechselst du zu einem anderen
- Neu: Overlay im Spiel. Ein Pfeil zeigt, wohin du das Schiff drehen musst, dazu die Entfernung zum Marker. Es ist durchsichtig, Klicks gehen hindurch, und es erscheint erst nach einem Klick auf „Navigieren“. Der Pfeil braucht Live-Daten und ein Schiff in Bodennähe. Das Spiel muss randlos (Borderless) laufen
- Neu: Meldungen im Overlay über abgeschlossene Aufträge mit Bezahlung, Ruf und neuen Blueprints. Anfangs aus
- „⚙ Anzeige“ → „Overlay im Spiel“ schaltet Navigation und Meldungen ein und aus
- „Eigenes Fenster“ zeigt dieselbe Navigation in einem kleinen Fenster, das im Vordergrund bleibt
- Kurs und Entfernung auf Planeten sind jetzt im laufenden Spiel erprobt: Ein Flug über 9 km endete 10 m neben der gespeicherten Stelle. Die Standort-Taste geht auch, während du am Boden liegst
- Behoben: Nach einem Neustart, während du am Boden lagst, wurde die Stelle nicht mehr als die deiner Leiche gespeichert
- Behoben: Nach einem nicht gemeldeten Respawn konnte eine Position an einem anderen Ort als die deiner Leiche gelten

## v0.18.1 – 27.12.2026

- Behoben: Die Standort-Taste tat im Spiel nichts, weil Star Citizen Tastenkürzel anderer Programme nicht durchlässt. Im laufenden Spiel erprobt: Der Chat geht auf, der Befehl wird abgeschickt und die Position kommt an. Noch nicht erprobt: Kurs und Entfernung auf einem Planeten und die Taste, während du am Boden liegst

## v0.18.0 – 27.12.2026

- Neu: Karte im Tab „Hauling“. Sie zeigt die Route, die Orte und mit Live-Daten deinen Standort
- Neu: „Letzter Tod“. Drück im Spiel die Standort-Taste (Einfg), wenn du am Boden liegst: LogHauler schickt `/showlocation` in den Spielchat und merkt sich die Stelle. Die Seite zeigt dann Kurs und Entfernung zu deiner Leiche, die Karte einen Totenkopf. Die Taste wirkt nur, wenn das Spiel vorne ist, und lässt sich unter „Live“ ändern oder ausschalten. Der Inhalt der Zwischenablage wird dabei ersetzt. Im laufenden Spiel noch nicht erprobt, Rückmeldungen sind willkommen
- Ohne die Taste zeigt LogHauler das Gebiet deines Todes, wenn das Spiel es im Log nennt
- Orte, Entfernungen und Frachtraum kommen jetzt aus dem installierten Spiel statt von UEX. Das Einlesen dauert nach einem Spiel-Update ein paar Sekunden
- Frachtraum: Bei Schiffen mit Frachtmodulen stehen alle Größen zur Wahl, zum Beispiel 64 oder 792 SCU bei der Galaxy
- Orte, die es mehrfach gibt (zum Beispiel Glaciem Ring): Es zählt die Kopie, die dem anderen Ende des Auftrags am nächsten liegt, markiert mit „(ungefähr)“
- Die Option `-RefreshUex` heißt jetzt `-RefreshData`, der alte Name geht weiter

## v0.17.0 – 25.12.2026

- Sprachdatei: neue Option „Debug Names entfernen“. Sie schneidet die internen Auftragsnamen am Ende der Auftragsbeschreibungen ab. Anfangs aus

## v0.16.2 – 25.12.2026

- Feed: Ein abgeschlossener Auftrag zeigt jetzt, welchen Blueprint er gab und welche noch fehlen. Kam nichts, weil du schon alles hast, was er geben kann, steht dort „Kein neuer Blueprint“ samt Namen. Das gilt auch für ältere Aufträge im Log
- Feed: Der Hinweis beim Annehmen eines solchen Auftrags ist besser zu sehen und nennt den Blueprint, den du schon hast

## v0.16.1 – 22.12.2026

- Sprachdatei: Die Markierung im Auftragstitel ist kürzer, `[BP 4]` statt `[BP 4 offen]`. Die Zahl sind die fehlenden Blueprints. Hast du alle, steht im Titel nichts mehr (bisher `[BP ok]`)

## v0.16.0 – 22.12.2026

- SCMDB: Die Seite scmdb.net muss nicht mehr offen bleiben. Es genügt, sie ab und zu für etwa zehn Sekunden zu öffnen: Sie bekommt alles Neue seit dem letzten Mal, auch nach mehr als 14 Tagen
- Der Hinweis auf scmdb.net erscheint nur noch, wenn Blueprints seit einer Woche warten, und „Ausblenden“ blendet ihn für eine Woche aus
- Auf scmdb.net von Hand entfernte Haken kommen nicht mehr bei jedem Verbinden zurück. „Alles noch einmal übertragen“ im Tab SCMDB übergibt die ganze Liste erneut
- Die erste Verbindung nach dem Update übergibt noch einmal die letzten 14 Tage

## v0.15.1 – 22.12.2026

- Sync: Das Senden als Host klappt wieder. ntfy.sh nimmt keine Nachrichten von Webseiten mehr an, deshalb sendet jetzt LogHauler.exe. Nur der Host braucht das Update

## v0.15.0 – 21.12.2026

- Sprachdatei: Aufträge mit Blueprint-Liste zeigen darüber die Belohnung („Belohnung: 21.500 aUEC“). Teilen sich mehrere Auftragsvarianten den Text, stehen alle Beträge da, ab fünf als Spanne
- Die Auftragsdaten werden nach dem Update einmal neu geladen

## v0.14.0 – 21.12.2026

- Feed: Beim Annehmen eines Auftrags siehst du sofort, ob er Blueprints gibt und welche davon dir noch fehlen. Das klappt auch, wenn mehrere Aufträge denselben Titel haben und nur manche Blueprints geben („[BP 8 offen]*“)
- Englische Anleitung: `MANUAL.txt`
- Die Auftragsdaten (ca. 14 MB) werden nach dem Update einmal neu geladen

## v0.13.0 – 21.12.2026

**Neu**
- Englische Oberfläche: Unter „⚙ Anzeige“ lässt sich die Sprache wählen, auch für das Menü am Symbol neben der Uhr. Beim ersten Start richtet sie sich nach Windows
- Sicherung: Im Tab „Übersicht“ speichert „Sicherung speichern“ Blueprint-Liste, Ruf, Kontostände, Korrekturen und Einstellungen in eine Zip-Datei. „Sicherung einspielen“ holt sie zurück, auch auf einem anderen PC. Der vorherige Stand bleibt im Ordner `data` erhalten

**Gut zu wissen**
- Nicht in der Sicherung: die Telemetry-Passphrase, der Sync-Code und die Sprachdatei
- Mit englischer Oberfläche heißt die Markierung im Spiel `[BP 4 open]` statt `[BP 4 offen]`

## v0.12.1 – 21.12.2026

**Verbessert**
- Die Exe ist nur noch etwa 13 MB groß statt 43 MB. .NET ist weiterhin enthalten, es muss nichts installiert werden

## v0.12.0 – 21.12.2026

**Neu**
- Changelog: Im Tab „Übersicht“ steht unter „Was ist neu?“, was sich in welcher Version geändert hat

## v0.11.0 – 21.12.2026

**Neu**
- Tab „Blueprints“: Die Etiketten Log, SCMDB und Von Hand lassen sich in der Liste per Klick setzen und wegnehmen. Weggenommene kommen auch durch einen neuen Import nicht wieder. Mindestens eines muss bleiben
## v0.10.0 – 21.12.2026

**Neu**
- LogHauler läuft jetzt als Symbol neben der Uhr statt in einem schwarzen Fenster. Klick: Seite öffnen, Rechtsklick: Menü mit „Beenden“. Windows versteckt neue Symbole oft hinter dem Pfeil ^
- Läuft Star Citizen und scmdb.net ist nicht verbunden, erscheint oben ein Hinweis mit „scmdb.net öffnen“ (nur, wenn du scmdb.net schon mit LogHauler benutzt hast)

**Verbessert**
- Warnungen stehen im Tab „Übersicht“, das vollständige Protokoll in `data\loghauler.log`

## v0.9.0 – 21.12.2026

**Neu**
- Updates: LogHauler sucht beim Start und alle sechs Stunden nach einer neuen Version und zeigt oben „Update auf v…“. Ein Klick lädt sie, prüft die Prüfsumme und startet LogHauler neu. Im Tab „Übersicht“ geht das auch automatisch, dann nur, solange Star Citizen nicht läuft. Abschalten: `-NoUpdate`
- Tab „SCMDB“: Auf Wunsch öffnet LogHauler scmdb.net bei jedem Start mit. Die Seite verbindet sich nur beim Laden

**Verbessert**
- Statt „Server nicht erreichbar“ steht jetzt klar da, dass LogHauler.exe nicht läuft
- Live-Daten: „Spiel ist aus“ und „Spiel sendet nichts“ statt „wartet“, mit Erklärung

## v0.8.1 – 21.12.2026

**Verbessert**
- Der SCMDB-Import liest jetzt den Export aus dem Profil auf scmdb.net („Tracking“ → „Export JSON“). Er enthält immer alle Haken, unabhängig von Filtern. Die CSV-Datei der Fabricator-Seite geht weiterhin

**Behoben**
- Blueprints, die in alten Logs anders heißen als heute im Spiel und auf SCMDB, standen doppelt oder nur als „Log“ in der Liste (Antium Arms Maroon, BlueFlame Racing Flight Suit). Sie werden jetzt zusammengeführt

## v0.8.0 – 21.12.2026

**Neu**
- Tab „Blueprints“: eigene Liste deiner Blueprints. Jeder Eintrag zeigt, woher er kommt (Log, SCMDB oder von Hand)
  - Neue Blueprints kommen beim Spielen dazu, alte Logs werden beim Start gelesen
  - Import der CSV-Datei von der Fabricator-Seite auf scmdb.net, für alles, was in keinem Log steht
  - Einträge hinzufügen, entfernen und zurückholen. Entfernte kommen durch einen Import nicht wieder
- Tab „Übersicht“: erklärt alle Funktionen, mit Datenschutz und Startoptionen

**Geändert**
- Die Markierungen in der Sprachdatei richten sich nach dem Tab „Blueprints“. Die Liste der fehlenden Blueprints im Tab „Sprachdatei“ entfällt, mit „Habe ich“ eingetragene Blueprints werden übernommen

## v0.7.0 – 21.12.2026

**Neu: Tab „Sprachdatei“**
- Installiert auf Wunsch [StarStrings](https://github.com/MrKraken/StarStrings) von MrKraken, direkt vom GitHub-Release des Projekts und passend zu LIVE oder PTU
- Markiert deine Blueprints im Spiel: `[BP 4 offen]` oder `[BP ok]` im Auftragstitel, `[x]` in den Blueprint-Listen
- Ergänzt Texte, die StarStrings nach einem Patch noch fehlen, aus den Spieldateien
- Trägt neue Blueprints und neue StarStrings-Versionen automatisch ein (abschaltbar)
- Liste aller fehlenden Blueprints mit Suche. „Habe ich“ ergänzt, was in keinem Log steht

Ohne Klick auf „Installieren“ wird nichts am Spielordner geändert, „Entfernen“ stellt den vorherigen Zustand wieder her. Zu sehen ist alles nach einem Neustart des Spiels. Abschalten: `-NoLang`

## v0.6.2 – 20.12.2026

**Behoben**
- Ein allein gemachter Auftrag wurde als Gruppe mit 2 Spielern angezeigt, wenn das Spiel nur den halben Lohn gezahlt hat. Auch der Ruf wurde dann halbiert
- Ob ein Auftrag geteilt war, entscheidet jetzt das Log. Der Lohn zeigt nur noch, durch wie viele geteilt wurde
- Kommt allein weniger Geld an, steht der Anteil beim Auftrag („nur 50 % des Lohns“). Der Ruf zählt dann voll und ist mit „≈“ als geschätzt markiert

Falsch gezählte Aufträge werden beim ersten Start korrigiert, solange sie noch im aktuellen Game.log stehen.

## v0.6.1 – 20.12.2026

**Neu**
- Der Feed ist jetzt ein Log mit dem Neuesten oben, darüber nur noch eine schmale Statuszeile. Ränge und Gelddetails lassen sich aufklappen
- Neue Aufträge und Blueprints erscheinen erst groß als Popup und wandern dann ins Log (Klick schließt das Popup)
- Blueprints haben einen eigenen, hervorgehobenen Eintrag
- Andere Änderungen am Kontostand stehen als kleine Zeile dazwischen (braucht die Live-Daten, siehe LIESMICH.txt)

Das Popup erscheint, solange der Tab „Feed“ oder das kleine Fenster offen ist.

## v0.6.0 – 19.12.2026

**Neu**
- Tab „Feed“: jeder abgeschlossene Auftrag erscheint als Karte mit Dauer, Lohn, Ruf, Aufstiegen und Blueprints
- Werte der Sitzung: Aufträge, Ruf und Lohn pro Stunde, dazu für jede Fraktion, wie viel Ruf, wie viele Aufträge und wie viel Zeit bis zum nächsten Rang etwa fehlen
- Geld: echter Kontostand mit Einnahmen und Ausgaben der Sitzung und von heute (braucht die Live-Daten, siehe LIESMICH.txt)
- Aus dem Geldeingang erkennt LogHauler, ob du allein oder in einer Gruppe warst und ob eine Teillieferung gekürzt wurde, und rechnet den Ruf entsprechend
- „Eigenes Fenster“: kleiner Feed, der über dem randlos laufenden Spiel bleibt

**Gut zu wissen**
- Mit „≈“ markierte Werte sind geschätzt. Dass der Ruf in der Gruppe genauso geteilt wird wie das Geld, ist bisher an einem Auftrag beobachtet
- Die Kürzung bei Teillieferungen folgt den Auftragsdaten von SCMDB und ist im Spiel noch nicht bestätigt
- Kontostände bleiben auf deinem PC (`data\money.jsonl`)

## v0.5.0 – 19.12.2026

**Neu**
- Tab „Ruf“: zeigt Stufe und Ruf je Fraktion und wie viel bis zur nächsten Stufe fehlt. Abgeschlossene Aufträge zählen automatisch dazu
- Startwerte per Screenshot: in der mobiGlas „REP“ öffnen, Fraktion anklicken, kurz warten und „Druck“ drücken. LogHauler liest Stufe und Balken selbst, jeder Abgleich lässt sich rückgängig machen

**Gut zu wissen**
- Die Werte sind geschätzt: Der Balken ist nur auf etwa 1–2 % genau lesbar
- Bei geteilten Aufträgen teilt LogHauler den Ruf durch die Zahl der Spieler (mit „≈“ markiert, bisher an einem Auftrag beobachtet)
- Die Erkennung braucht die englische Spieloberfläche und ist nur mit 3440x1440 getestet. Sonst von Hand eintragen
- Für die Rufwerte lädt LogHauler nach jedem Patch einmal ca. 14 MB von GitHub (Daten von SCMDB). Abschalten: `-NoRep`

## v0.4.0 – 19.12.2026

**Neu**
- Live-Daten aus dem Spiel (optional, ab Star Citizen 5.0) über die offizielle Telemetry API: Die Route startet an deinem Standort, dazu kommen nächster Stopp, Ankunftszeit beim Quantumsprung und der Laderaum deines Schiffs als Vorschlag. Einrichtung: „📡 Live“ auf der Seite, siehe LIESMICH.txt
- Umstellung auf .NET 10. Es ist weiterhin nichts zu installieren, die Exe ist dadurch aber ~42 MB groß

**Gut zu wissen**
- Die Live-Daten sind neu und noch wenig erprobt. Ohne Einrichtung arbeitet LogHauler wie bisher
- Bleibt die Anzeige auf „wartet“, „Game Telemetry“ im Spiel einmal aus- und wieder einschalten
- Die Live-Daten bleiben auf deinem PC, der Standort wird auch im Sync nicht geteilt

## v0.3.0 – 18.12.2026

**Neu**
- Blueprint-Abgleich mit scmdb.net: erhaltene Blueprints werden auf der geöffneten Seite automatisch angehakt (LIVE/HOTFIX), die letzten 14 Tage werden nachgetragen. Einrichtung: siehe LIESMICH.txt. Abschalten: `-NoScmdb`
- Oberfläche mit Tabs (Hauling, SCMDB); der SCMDB-Tab zeigt Verbindung und erhaltene Blueprints
- Übersetzte oder durch Mods (z. B. StarStrings) geänderte Item-Namen werden für den Abgleich ins englische Original zurückübersetzt

## v0.2.0 – 31.10.2026

Erste öffentliche Version: einzelne Exe (~100 KB, keine Installation), Game.log-Auswertung, Texterkennung der Abholorte, Routenberechnung mit Laderaum, Quantum-Zeiten S1–S4, Sync-Modus für gemeinsames Fliegen.
