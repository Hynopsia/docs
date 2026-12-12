---
title: "Flugpläne"
description: "Aktuelle offizielle Strecken suchen, Flüge buchen, Reisepläne generieren und fehlende aktuelle Strecken vorschlagen."
---

<iframe src="https://www.youtube.com/embed/2-IlgTrcdRw" title="YouTube-Videoplayer" frameborder="0" className="w-full aspect-video rounded-xl" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen />

<iframe src="https://www.youtube.com/embed/JtnQWu_GHqM" title="YouTube-Videoplayer" frameborder="0" className="w-full aspect-video rounded-xl" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen />

# Flugpläne

Flugpläne ist die wichtigste Seite des Freien Flugs für aktuelle offizielle Airline-Strecken.

Hier suchst du Strecken manuell, generierst einen Reiseplan und reichst fehlende aktuelle Strecken zur Prüfung ein.

Diese Seite gilt für den Freien Flug. Der Karrieremodus hat seinen eigenen Dispatch-Ablauf.

## Modi

Flugpläne hat zwei Modi:

| Modus | Verwende ihn, wenn |
| --- | --- |
| Manual Bid | Du gezielt Strecken suchen und jeweils einen Flug buchen willst. |
| Weather Scout | Du möchtest, dass FlyHub aktuelle Strecken anhand von Live-METAR-Wetter, VFR-Fenstern, anspruchsvollen Anflügen, Szenerie und wetterbewerteten Streckenkarten findet. |
| Scheduler | Du möchtest, dass FlyHub anhand deiner Filter einen Mehrstrecken-Reiseplan erstellt. |

Oben auf der Seite wechselst du zwischen Manual Bid, Weather Scout und Scheduler.

Die vollständige Anleitung zur wetterbasierten Suche findest du unter [Weather Scout](/de/weather-scout).

## Kostenlos und Premium

Kostenlose Nutzer können Strecken buchen von:

- Den fünf wöchentlich wechselnden Airlines.
- Ihrer einen monatlichen Airline-Wahl.

Premium-Nutzer können bei allen aktiven offiziellen FlyHub-Airlines buchen.

Flugpläne verwendet nur Airlines aus der offiziellen FlyHub-Airline-Liste. Wenn du eine Airline fliegen willst, die nicht in dieser Liste steht, nutze als Premium-Nutzer [Manuelle Flüge](/de/manual-flights).

## Überblick Manual Bid

<Frame>
  ![Screenshot 2026 05 02 202008](/images/Screenshot-2026-05-02-202008.png)
</Frame>

Mit Manual Bid durchsuchst du die aktuelle Flugplan-Datenbank.

Nutze ihn, wenn du schon weißt, was du fliegen willst, oder wenn du nach Airline, Flugzeug, Flughafen, Distanz oder Flugzeit stöbern möchtest.

## Manual-Bid-Filter

### Airline

Mit Airline wählst du eine oder mehrere Fluggesellschaften aus.

Kostenlose Nutzer können nur Airlines auswählen, die über die wöchentliche Rotation oder die monatliche Wahl verfügbar sind. Gesperrte Airlines können als nicht verfügbar erscheinen oder einen Premium-Hinweis zeigen.

Premium-Nutzer können jede aktive offizielle Airline auswählen.

### Airline-Typ

Du kannst die Airline-Liste nach Betriebsart eingrenzen:

- Passagier.
- Fracht.
- Passagier/Fracht.

Nutze das, wenn du reine Frachtbetreiber oder reine Passagierbetreiber vermeiden willst.

### Flugzeug

Mit Flugzeug wählst du die Flugzeugtypen aus, die du fliegen willst.

Die Flugzeugliste richtet sich nach den ausgewählten Airlines und den verfügbaren Flottendaten im Flugplan.

Wenn du kein Flugzeug auswählst, durchsucht FlyHub alle Flugzeugtypen, die zu deinen übrigen Filtern passen.

### Flugzeug abgleichen

Flugzeug abgleichen filtert die Airline-Liste anhand des ausgewählten Flugzeugs.

Nutze das, wenn in der Airline-Liste nur Airlines erscheinen sollen, die die ausgewählten Flugzeugtypen betreiben.

Beispiel: Wenn du A320 auswählst und Flugzeug abgleichen aktivierst, blendet FlyHub Airlines aus, die in den verfügbaren Flugplandaten keine A320-Strecken haben.

### Abflug und Ankunft

Mit Abflug und Ankunft suchst du nach Flughafen.

Du kannst eingeben:

- Einen vollständigen ICAO-Code, etwa `KJFK`.
- Ein Präfix, etwa `KJ`, um Flughäfen zu durchsuchen, die damit beginnen.

Mit dem Tausch-Button tauschst du Abflug und Ankunft.

### Distanzbereich

Distanzbereich filtert Strecken nach Seemeilen.

Nutze ihn, um Folgendes zu finden:

- Kurzstrecken.
- Mittelstrecken.
- Langstrecken.

### Flugzeit

Flugzeit filtert nach der geschätzten Dauer.

Nutze ihn, wenn du weißt, wie viel Zeit du zum Fliegen hast.

Wenn Flugzeugfilter ausgewählt sind, prüft FlyHub außerdem flugzeugspezifische Flugzeitschätzungen, sofern verfügbar.

## Manual Bid Schritt für Schritt

1. Öffne Flugpläne.
2. Wähle Manual Bid.
3. Wähle Filter für Airlines, Flugzeuge, Abflug, Ankunft, Distanz oder Flugzeit.
4. Klicke auf Strecken suchen.
5. Prüfe die Streckenergebnisse.
6. Klicke bei der gewünschten Strecke auf Buchen.
7. Hat die Strecke mehrere Flugzeugtypen, wähle das Flugzeug, das du fliegen willst.
8. Bestätige die Buchung.
9. Öffne Meine Flüge, wenn du loslegen willst.

## Streckenergebnisse

Streckenergebnisse können Folgendes anzeigen:

- Airline.
- Flugnummer.
- Start.
- Ziel.
- Distanz.
- Geschätzte Flugzeit.
- Flugzeugoptionen.
- Buchen-Aktion.

Hat eine Strecke mehr als eine Flugzeugoption, bittet FlyHub dich, vor der Buchung eine auszuwählen.

## Scheduler-Überblick

<Frame>
  ![Screenshot 2026 05 02 202110](/images/Screenshot-2026-05-02-202110.png)
</Frame>

Der Scheduler erstellt anhand deiner Regeln einen Mehrstrecken-Reiseplan.

Nutze ihn, wenn FlyHub eine ganze Reise zusammenstellen soll, statt eine Strecke nach der anderen zu suchen.

## Scheduler-Einstellungen

### Anzahl der Etappen

Wähle, wie viele Flüge der Reiseplan enthalten soll.

Jede erzeugte Etappe wird zu einer Buchung, sobald du den Reiseplan speicherst.

### Routing-Typ

| Typ | Was er macht |
| --- | --- |
| Zufällig | Erstellt eine Reihe gültiger Strecken anhand deiner Filter. |
| Durchgehend | Erstellt eine Kette, bei der jede Etappe möglichst am Ankunftsflughafen der vorherigen anschließt. |
| Rundflug | Erstellt Hub-basierte Paare, die zum selben Hub zurückkehren. |

### Start- und Zielflughafen

Beim durchgehenden Routing kannst du einen Startflughafen und einen Zielflughafen eingeben.

Nutze das, wenn der Reiseplan an einem bestimmten Ort beginnen oder enden soll.

### Hub für Rundflüge

Gib beim Routing-Typ Rundflug den Hub-Flughafen ein.

Rundflug-Reisepläne brauchen eine gerade Anzahl an Etappen, weil jede Hinflug-Etappe einen Rückflug braucht.

### Rückflug-Dubletten vermeiden

Diese Option vermeidet doppelte Hin- und Rückpaare, wenn du Reisepläne ohne Rundflug erstellst.

Beispiel: Hat FlyHub bereits `KJFK -> KBOS` verwendet, versucht es, im selben Reiseplan nicht zusätzlich `KBOS -> KJFK` zu verwenden.

### Airline und Flugzeug

Wähle Airlines und Flugzeuge aus, bevor du generierst.

Der Scheduler braucht mindestens eine berechtigte Airline. Flugzeugfilter schränken die erzeugten Strecken auf passende Typen ein.

### Distanz und Flugzeit

Distanz und Flugzeit funktionieren wie die Filter im Manual Bid, gelten aber für jede erzeugte Etappe.

### Flughafenregeln

<Frame>
  ![Bild](/images/image.png)
</Frame>

Mit Flughafenregeln steuerst du, welche Flughäfen der Generator verwenden darf.

Du kannst:

- Pflicht-Flughäfen festlegen.
- Flughäfen ausschließen.
- Voreinstellungen speichern.
- Voreinstellungen später wieder laden.
- Szenerie-Präferenzregeln verwenden.

Flughafenregeln und Szenerie-Präferenzen nutzen dieselbe Szenerie-Flughafenliste, die im [Scenery Scanner](/de/scenery-scanner) erklärt wird.

Eingeschlossene Flughäfen sagen FlyHub, dass es versuchen soll, diese Flughäfen in den Reiseplan aufzunehmen.

Ausgeschlossene Flughäfen sagen FlyHub, dass es diese Flughäfen nicht verwenden soll.

Ein Flughafen kann nicht gleichzeitig eingeschlossen und ausgeschlossen sein.

### Szenerie-Präferenz

Wenn du den [Scenery Scanner](/de/scenery-scanner) nutzt, kann der Scheduler deine gescannten und manuell hinzugefügten Szenerie-Flughäfen verwenden.

Optionen:

- Aus: keine Szenerie-Filterung.
- Bevorzugen: FlyHub bevorzugt Flughäfen, für die du Szenerie hast.
- Nur: FlyHub verwendet, wenn möglich, nur Flughäfen aus deiner Szenerieliste.

Du kannst außerdem festlegen, welche Szenerie-Quellen zählen, etwa MSFS, X-Plane oder manuelle Einträge. Die Einrichtungsanleitung findest du unter [Scenery Scanner](/de/scenery-scanner).

## Scheduler Schritt für Schritt

1. Öffne Flugpläne.
2. Wähle Scheduler.
3. Wähle die Anzahl der Etappen.
4. Wähle Zufällig, Durchgehend oder Rundflug.
5. Lege bei Bedarf Start-, Ziel- oder Hub-Flughafen fest.
6. Wähle Airlines.
7. Wähle Flugzeugtypen, wenn du die Flotte einschränken willst.
8. Lege Distanz- und Flugzeitbereiche fest.
9. Füge bei Bedarf Flughafenregeln hinzu.
10. Wähle bei Bedarf Szenerie-Präferenzen.
11. Klicke auf Reiseplan generieren.
12. Prüfe die erzeugten Etappen auf Karte und Liste.
13. Wähle für jede Etappe, die noch ein Flugzeug braucht, ein Flugzeug aus.
14. Klicke auf In Meine Flüge speichern.

## Reiseplan speichern

Wenn du einen Reiseplan speicherst, fügt FlyHub alle erzeugten Etappen zu Meine Flüge hinzu.

Jede Etappe wird zu einer anstehenden Buchung. Du kannst sie dann im Kalender einplanen oder in Meine Flüge der Reihe nach starten.

## Strecke vorschlagen

<Frame>
  ![Screenshot 2026 05 02 202218](/images/Screenshot-2026-05-02-202218.png)
</Frame>

Nutze Strecke vorschlagen nur für aktuelle offizielle Flugplan-Strecken.

Reiche einen Vorschlag für Flugpläne ein, wenn:

- Die Strecke in den letzten 2 Monaten betrieben wurde.
- Die Airline bereits Teil der offiziellen FlyHub-Airline-Liste ist.
- Die Strecke in der neuesten Datenaktualisierung fehlt.

Reiche keine Vorschläge für ältere Strecken ein.

Ältere Strecken gehören zu [Historische Strecken](/de/historical-routes).

Reiche keine Flugplan-Vorschläge für Airlines ein, die nicht Teil der offiziellen FlyHub-Airline-Liste sind. Premium-Nutzer, die eine Airline außerhalb der Liste fliegen wollen, sollten [Manuelle Flüge](/de/manual-flights) verwenden.

## Strecke vorschlagen Schritt für Schritt

1. Klicke auf Strecke vorschlagen.
2. Gib den ICAO-Code der Airline ein.
3. Gib die Flugnummer ein.
4. Gib den ICAO-Code des Starts ein.
5. Gib den ICAO-Code des Ziels ein.
6. Gib den Flugzeugtyp oder die Typen ein.
7. Füge einen Nachweis-Link hinzu, wenn du einen hast.
8. Reiche den Vorschlag ein.

Admins prüfen Vorschläge, bevor sie in FlyHub erscheinen.

## Häufige Fehler

- Eine alte Strecke in Flugpläne statt in Historische Strecken vorschlagen.
- Eine Strecke für eine Airline vorschlagen, die nicht in der offiziellen FlyHub-Airline-Liste steht.
- Vergessen, vor dem Speichern eines erzeugten Reiseplans ein Flugzeug auszuwählen.
- Rundflug mit einer ungeraden Anzahl an Etappen verwenden.
- Denselben Flughafen ausschließen, den du als Start, Ziel oder Hub eingegeben hast.
