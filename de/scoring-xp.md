---
title: Bewertung und XP
description: Erfahre, wie FlyHub Flüge bewertet, Abzüge anwendet, XP vergibt und Piloten im Online- und Offline-Tracking einordnet.
icon: "star"
sidebarTitle: "Bewertung und XP"
---

FlyHub nutzt Bewertungen, um zu messen, wie sicher und realistisch ein Flug durchgeführt wurde.

Es gibt zwei getrennte Ergebnisse:

- **Flugwertung** ist die Leistungsbewertung des Flugs, auf einer Skala von 0 bis 10.
- **XP** sind die Erfahrungspunkte aus dem Flug, basierend auf den tatsächlich geflogenen Stunden, der Endwertung und etwaigen XP-Modifikatoren.

Online-Flüge werden anhand der Simulator-Telemetrie bewertet. Offline-Flüge werden anhand deiner Check-ins, deines Debriefings, deines Vertrauenswerts, der Plausibilität und der Pünktlichkeit bewertet.

## Online- und Offline-Bewertung

| Tracking-Modus | So wird bewertet | XP-Verhalten |
| :--- | :--- | :--- |
| Online-Tracking | FlyHub liest während des Flugs Simulator-Telemetrie. Es kann die Landung, die Pistenbenutzung, flugzeugspezifische Start- und Landegrenzen, OFP-Gewichts- und Treibstoffeinhaltung, Geschwindigkeitsbeschränkungen, Rollgeschwindigkeit, Lichter, Fahrwerk, Höhenmesser, Anflugstabilität, Bounces, Abstürze und Telemetrie-Ereignisse bewerten. | Volle XP sind verfügbar, es sei denn, Abzüge, Crash-Erkennung, SimRate oder andere Modifikatoren verringern sie. |
| Manuell und Offline-Modus | Du absolvierst den Flug über Pflicht-Check-ins und ein abschließendes Debriefing. FlyHub bewertet den Flug anhand deiner Eingaben, der Plausibilität der Strecke, des Zeitablaufs und des Vertrauens. | Offline-XP sind reduziert, weil FlyHub die vollständige Telemetrie nicht verifizieren kann. Pünktlichkeit und Vertrauen können den Offline-Multiplikator verbessern. |

## Was die Flugwertung bedeutet

FlyHub beginnt mit der Landung und passt die Wertung dann für den Rest des Flugs an.

Die im Flugbuch angezeigte Wertung ist die **Endwertung**, nicht nur der rohe Touchdown-Wert.

Die Endwertung kann Folgendes enthalten:

- Touchdown-Abzug (aus der G-Kraft bei der Landung, siehe Landungsbewertung).
- Pistenausrichtung und Analyse der Aufsetzzone.
- Betriebliche Abzüge.
- Anflug- und Landeabzüge.
- Absturz- oder Betrugserkennung.
- Ausgleich bei schwierigen Bedingungen, wenn der Flug schwerer war als üblich.

Die Endwertung ist auf den normalen Bereich von 0 bis 10 begrenzt. Ein schwerer Absturz oder eine Betrugserkennung kann die Wertung auf 0 setzen.

## XP-Formel

FlyHub berechnet die Basis-XP aus den tatsächlich geflogenen Stunden und deiner Endwertung. Dieselbe Formel gilt im Freien Flug, im Karrieremodus und in der VA-Welt.

```text
Hours = time in the air, capped at (Distance NM / 250) + 0.5
XP    = (270 + 345 x Hours^0.75) x (Final Score / 9)^2
```

Beispiel:

```text
1000 NM flight, 2 h 20 min in the air, 9.5 final score

(270 + 345 x 2.33^0.75) x (9.5 / 9)^2 = 1027 XP
```

- **Echte Stunden zählen, nicht die Distanz.** Schneller zu fliegen oder Zeitbeschleunigung zu nutzen bringt keine zusätzlichen XP. Die Distanzbegrenzung verhindert nur, dass Warteschleifen oder Kreisen zusätzliche Stunden bringen.
- **Lange Flüge zahlen mehr, mit abnehmendem Ertrag.** Ein 12-Stunden-Flug bringt etwa das Vierfache der XP eines 1-Stunden-Flugs, nicht das Zwölffache.
- **Die Wertung multipliziert die XP.** Eine 9 ist die Referenzwertung:

| Endwertung | 10 | 9.5 | 9 | 8 | 7 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| XP-Multiplikator | x1.23 | x1.11 | x1.00 | x0.79 | x0.60 | x0.31 |

XP werden bei Abschluss jedes Flugs gespeichert. Flüge, die vor Einführung dieser Formel abgeschlossen wurden, behalten die XP, die sie damals erhalten haben.

## XP-Modifikatoren

XP können verändert werden, nachdem die Basis-XP berechnet wurden.

| Modifikator | Was er bewirkt |
| :--- | :--- |
| Online-Flug ohne XP-Abzüge | Verwendet die volle Basis-XP. |
| Offline-Flug | Wendet einen Offline-Multiplikator an, basierend auf Vertrauen, Plausibilität, Qualität des Debriefings und Pünktlichkeit. |
| SimRate oder Zeitkompression | Verringert XP, wenn der Flug deutlich schneller abgeschlossen wird als die geplante Zeit in der Luft. |
| VATSIM- oder IVAO-Netzwerkbonus | Fügt +10 % XP hinzu, wenn FlyHub verifizieren kann, dass mindestens 80 % des Flugs online im passenden Netzwerkkonto geflogen wurden. |
| Absturz | Vergibt 0 XP für den Flug. |
| Betrugserkennung | Kann Wertung und XP auf 0 setzen. |

## Landungsbewertung

Bei Online-Flügen bewertet FlyHub die Landung vor allem anhand der **Touchdown-G-Kraft**.

Die Vertikalgeschwindigkeit wird weiterhin im Flugbericht angezeigt, aber die G-Kraft ist das bessere Maß dafür, was das Flugzeug beim Aufsetzen tatsächlich erlebt hat. Ein Aufsetzen kann in Fuß pro Minute niedrig wirken und trotzdem hart sein, wegen der Fluglage, eines Bounces, Änderungen der Sinkrate, des Pistengefälles oder der Fahrwerkskompression.

Jeder Flug startet bei **10.00**. Die Touchdown-G-Kraft legt die Landungsbewertung fest, und jeder andere Abzug wird danach abgezogen. Im Flugbericht erscheinen Punkteverluste beim Aufsetzen als eigene Karte **Touchdown** unter Wertungsanpassungen, neben Karten wie Höhenmessereinstellung oder Landegenauigkeit. Die Karten sind nach Punkteverlust sortiert. Jede erklärt, was passiert ist, zeigt die wichtigsten Werte, gibt einen Tipp für das nächste Mal und hält die Rohdaten unter **Technische Daten** bereit.

| Touchdown-Bereich | Touchdown-G-Kraft | Abzug |
| :--- | :--- | :--- |
| Butter (zu weich) | Unter 1.05 G | 0 bis 0.50, steigt, je weicher das Aufsetzen ist. Erreicht 0.50 bei 0.85 G oder weniger. Siehe Warum Butter-Landungen bestraft werden. |
| Sehr gut | 1.05 G bis 1.40 G | Keiner. Das ist der Zielbereich. |
| Gut | 1.40 G bis 1.70 G | 0 bis 1.00, steigt mit der G-Kraft. |
| Fest | 1.70 G bis 2.00 G | 1.00 bis 1.30. |
| Hart | 2.00 G bis 2.20 G | 1.30 bis 1.60. |
| Sehr hart | 2.20 G bis 2.50 G | 1.60 bis 2.00. |
| Schwer | 2.50 G bis 3.00 G | 3.00. |
| Strukturell | Über 3.00 G | Die Landungsbewertung sinkt auf 0. |

Die Landungsbewertung wird auf eine Nachkommastelle gerundet. Eine „gefettete“ Landung mit 1.00 G liegt zum Beispiel im Bereich Butter und verliert 0.10, der Flug startet also mit 9.90, bevor andere Abzüge greifen.

Werden bei der Landung schwierige Bedingungen erkannt, erweitert sich der Bereich Sehr gut bis 1.50 G und der Bereich Gut bis 1.80 G. Siehe Ausgleich bei schwierigen Bedingungen.

### Durchstarten

Wenn du nach dem Aufsetzen auf der Piste durchstartest, bewertet FlyHub nur deine letzte Landung. Das Aufsetzen, von dem du abgehoben hast, zählt nicht.

Die Ausnahme ist ein Absturz. Hat das frühere Aufsetzen bereits die Absturzbedingungen erfüllt, bleibt es die gewertete Landung, auch wenn du durchstartest und erneut landest. Siehe Crash-Erkennung.

FlyHub prüft außerdem, ob das Aufsetzen brauchbar und sicher war. Ein weiches Aufsetzen ist nicht automatisch perfekt, wenn es ein langes Schweben, eine ungünstige Platzierung auf der Piste, ein Risiko des Überrollens oder eine schwache Richtungskontrolle verursacht.

## Warum Butter-Landungen bestraft werden

In der Simulator-Community gilt eine „Butter“-Landung (ein Aufsetzen so weich, dass du es kaum spürst) oft als Ziel. Echte Verkehrspiloten fliegen nicht so. Sie streben ein **festes, positives Aufsetzen** an der richtigen Stelle der Piste an, und die Flugausbildung betrachtet ein langes, schwebendes Ausrunden als Fehler. FlyHub bewertet Landungen so, wie es eine Airline tun würde. Deshalb erhält ein Aufsetzen unter **1.05 G** nie eine volle 10.

### Was bei einer Butter-Landung schiefgeht

<AccordionGroup>
  <Accordion title="Du verbrauchst Piste beim Schweben">
    Ein sehr weiches Aufsetzen bedeutet meist, dass du die Ausrundung hältst und das Flugzeug knapp über der Piste schwebt. Bei typischen Anfluggeschwindigkeiten legst du etwa 70 m (230 ft) pro Sekunde zurück. Ein paar Sekunden Schweben können das Aufsetzen hunderte Meter hinter die Aufsetzzone verschieben. Veröffentlichte Landestrecken setzen eine normale Ausrundung und ein normales Aufsetzen voraus, daher geht jeder geschwebte Meter von deiner Sicherheitsreserve ab. Pistenverlassen und Überrollen gehören zu den häufigsten Unfallarten bei Verkehrsflugzeugen, und lange, geschwebte Landungen sind eine bekannte Ursache.
  </Accordion>
  <Accordion title="Das Flugzeug „merkt“ spät, dass es gelandet ist">
    Bodenspoiler, Autobremsen und Umkehrschub hängen davon ab, dass das Flugzeug erkennt, am Boden zu sein (Gewicht-auf-Rädern-Sensoren und Radrotation). Ein kaum spürbares Aufsetzen kann diese Erkennung verzögern. Bis die Spoiler ausfahren, erzeugen die Flügel noch Auftrieb, die Räder tragen weniger Gewicht, die Bremswirkung ist schwächer, und das Flugzeug neigt eher zum Rutschen oder Prellen.
  </Accordion>
  <Accordion title="Weniger Grip auf nassen oder verschmutzten Pisten">
    Auf einer nassen Piste drückt ein positives Aufsetzen die Reifen durch den Wasserfilm, sodass sie auf dem Belag greifen. Ein sanftes Aufsetzen lässt die Reifen auf dem Wasser gleiten, was das Risiko von Aquaplaning erhöht. Handbücher der Flugzeughersteller empfehlen ausdrücklich ein festes Aufsetzen auf nassen und verschmutzten Pisten.
  </Accordion>
  <Accordion title="Schlechtere Kontrolle bei Seitenwind und Böen">
    Schwebst du im Seitenwind, hat der Wind mehr Zeit, das Flugzeug seitlich zu drücken oder von der Mittellinie abzutreiben. Fest aufgesetzte Räder und die Bugradlenkung übernehmen die Richtungskontrolle besser.
  </Accordion>
  <Accordion title="Höheres Risiko für Heckaufschläge und Bounces">
    Eine verlängerte Ausrundung bedeutet, die Nase höher zu ziehen, während die Geschwindigkeit abnimmt. Das erhöht das Risiko eines Heckaufschlags, und ein spätes, weiches Aufsetzen mit noch tragenden Flügeln endet oft in einem Bounce.
  </Accordion>
  <Accordion title="Eine feste Landung ist keine harte Landung">
    Verkehrsflugzeuge sind dafür gebaut, bei jedem Flug normale positive Aufsetzer auszuhalten. Eine feste Landung liegt deutlich innerhalb der Auslegungsgrenzen des Flugzeugs und beschädigt es nicht. Strukturprüfungen werden erst bei viel höheren Aufschlägen relevant, die FlyHub in den Bereichen Schwer und Strukturell bewertet.
  </Accordion>
</AccordionGroup>

Passagiere mögen eine sanfte Landung, und FlyHub bestraft weiche, aber positive Aufsetzer nicht: Alles von 1.05 G bis 1.40 G erhält eine volle 10. Nicht belohnt wird, wenn man den weichsten möglichen Wert auf Kosten von Piste, Bremsen und Kontrolle jagt.

### So bewertet FlyHub es

- Unter **1.05 G** liegt das Aufsetzen im Bereich **Butter**. Der Abzug beginnt bei 0 und steigt, je weicher das Aufsetzen wird, bis auf **0.50** bei **0.85 G** oder weniger.
- Da die Landungsbewertung auf eine Nachkommastelle gerundet wird, kann ein Aufsetzen knapp unter 1.05 G dennoch auf 10.00 gerundet werden. Bei etwa 1.00 G kostet es 0.10.
- Der Abzug erscheint im Flugbericht als **Touchdown (Butter)** mit einem Link zurück zu diesem Abschnitt.
- Schweben kostet meist mehr als die Touchdown-Zeile allein. Hast du hinter der Aufsetzzone aufgesetzt, gilt zusätzlich der Langlandungs-Abzug der Pistenbewertung.
- Schwierige Bedingungen erweitern die oberen Bereiche, die untere Grenze von 1.05 G bleibt aber gleich.

### So landest du im Zielbereich

<Tip>
- Fliege einen stabilen Anflug und ziele auf die Markierungen der Aufsetzzone, nicht auf das weichste Aufsetzen.
- Runde aus, um den Sinkflug zu stoppen, nicht um das Aufsetzen zu verhindern. Sobald die Fluglage stimmt, lass das Flugzeug auf der Piste absetzen.
- Halte das Flugzeug nicht über der Piste, um die letzten Fuß pro Minute abzubauen.
- Auf nassen Pisten, kurzen Pisten oder bei böigem Seitenwind solltest du ein bewusst festes Aufsetzen einplanen.
</Tip>

## Pistenbewertung

FlyHub prüft das Pistenverhalten bei Start und Landung, wenn die Telemetrie genügend Daten hat.

### Prüfungen bei der Landung

FlyHub kann bewerten:

- Ob du auf oder nahe der richtigen Pistenoberfläche gelandet bist.
- Ob das Flugzeug auf der Pistenmittellinie ausgerichtet war.
- Ob das Aufsetzen in einer vernünftigen Aufsetzzone lag.
- Ob die Landung zu kurz, zu lang oder jenseits des sicheren Aufsetzbereichs war.
- Ob das Flugzeug während des Ausrollens die Pistenränder verlassen hat.
- Ob das Flugzeug über die Piste hinausgerollt ist.
- Ob schwierige Bedingungen wie Seitenwind die Landung beeinflusst haben.

Eine Landung auf der Mittellinie und ein Aufsetzen in einer vernünftigen Zone schützt die Wertung. Ein Aufsetzen weit hinten auf der Piste, eine Landung außerhalb der Mitte, das Verlassen des Belags oder ein Überrollen können Abzüge verursachen, selbst wenn die G-Kraft beim Aufsetzen niedrig war.

Microsoft Flight Simulator meldet eine Piste oft so, dass sie genau an ihren Schwellen endet, ohne den befestigten Überlaufbereich dahinter. Zeigen reale Pistendaten mehr als 150 m befestigte Fläche hinter den Schwellen, nutzt FlyHub diese Fläche für die Überrollprüfung. Ein normales Ausrollen auf diese Fläche zählt nicht als Überrollen.

### Prüfungen beim Start

FlyHub kann außerdem den Startlauf prüfen.

Es kann erkennen:

- Ausrichtung beim Start auf der Piste.
- Ob das Flugzeug zu weit von der Mittellinie entfernt war.
- Ob das Flugzeug außerhalb des Pistenbelags abgehoben hat.
- Ob das Flugzeug beim Start die Piste verlassen hat.
- Überrollverhalten beim Start.
- Schwierige Bedingungen während des Startlaufs.

Diese Prüfungen sollen unsichere Pistennutzung erfassen, nicht normale kleine Korrekturen bestrafen.

## Flugzeugspezifische Start- und Landegrenzen

Kann FlyHub den Flugzeugtitel des Simulators einem veröffentlichten Flugzeugprofil zuordnen, gelten die Grenzen für dieses Flugzeug. Die Prüfungen werden dadurch realistischer als mit einer allgemeinen Grenze für jedes Flugzeug.

Die Flugzeugzuordnung nutzt die Flugzeuginformationen des Simulators.

<Note>
Kann FlyHub das Flugzeug nicht sicher zuordnen, werden diese zusätzlichen flugzeugspezifischen Prüfungen übersprungen. Dein Flug wird nicht für eine Grenze bestraft, die FlyHub nicht verifizieren kann.
</Note>

### Klappenkonfiguration

FlyHub prüft die Klappeneinstellung, die beim Start und bei der Landung verwendet wurde, wenn ein Profil den entsprechenden Klappenbereich enthält.

Der Flugbericht nutzt diese Abzugsnamen:

| Abzug im Bericht | Bedeutung |
| :--- | :--- |
| Klappenkonfiguration beim Start | Die Klappeneinstellung beim Start lag außerhalb des veröffentlichten Startbereichs des Flugzeugs. |
| Klappenkonfiguration bei der Landung | Die Klappeneinstellung bei der Landung lag außerhalb des veröffentlichten Landebereichs des Flugzeugs. |

FlyHub rechnet die Klappensteuerung des Simulators vor dem Vergleich mit dem Flugzeugprofil in eine normierte Position um. So lassen sich unterschiedliche Klappenachsen und Rastsysteme vergleichen. Ein fehlendes oder nicht zugeordnetes Flugzeugprofil erzeugt keinen Abzug für falsche Klappen.

### Landekonfiguration unter 1.000 Fuß

Bei Flugzeugprofilen mit Prüfung der Landekonfiguration muss das Fahrwerk ausgefahren sein, und die erforderliche Klappenkonfiguration muss bis **1.000 Fuß AGL** im Endanflug vollständig und stabil sein.

Ist die Konfiguration unterhalb dieser Grenze unvollständig, kann der Bericht **Späte Landekonfiguration** anzeigen. Die Prüfung gehört zum tatsächlich abgeschlossenen Landeversuch. Ein Durchstarten gibt dir einen weiteren Landeversuch, statt einen früheren Versuch dauerhaft in die letzte Landung zu übernehmen.

### Nick- und Querlage

FlyHub berücksichtigt das Pistengefälle bei der Bewertung der Nicklage. Ist eine verlässliche Pistenhöhe verfügbar, wird die Nicklage relativ zur Piste interpretiert und nicht so, als wäre eine ansteigende oder abfallende Piste eben. Fehlt eine verlässliche Pistengeometrie, erfindet FlyHub kein Gefälle und nutzt die vorhandenen Fluglagendaten des Flugzeugs.

Flugzeugspezifische Lageabzüge nutzen folgende Berichtsnamen:

| Berichtsabzug | Bedeutung |
| :--- | :--- |
| Heckaufschlag beim Start | Die Nicklage beim Start überschritt die Heckfreigabe-Grenze des Flugzeugprofils. |
| Heckaufschlag bei der Landung | Die Nicklage beim Aufsetzen überschritt die Heckfreigabe-Grenze des Flugzeugprofils. |
| Flügel-/Triebwerksgondel-Aufschlag beim Start | Die Querlage beim Start überschritt die Bodenfreigabe-Grenze des Flugzeugprofils. Je nach Flugzeug steht das für eine Flügelspitze, eine Triebwerksgondel oder ein ähnliches tief angebrachtes Bauteil. |
| Flügel-/Triebwerksgondel-Aufschlag bei der Landung | Die Querlage beim Aufsetzen überschritt die Bodenfreigabe-Grenze des Flugzeugprofils. |

Diese Prüfungen werden beim Übergang zum Start oder zur Landung ausgewertet, nicht als neuer Abzug jede Sekunde. Jede nicht bestandene Prüfung wird im Bericht einmal angezeigt und hat genau eine entsprechende Markierung auf der Karte.

### Rücken- und Seitenwindgrenzen

FlyHub berechnet beim Start und bei der Landung die Windkomponente längs und quer zur Piste. Diese Komponenten vergleicht es mit dem zugeordneten Flugzeugprofil.

| Berichtsabzug | Bedeutung |
| :--- | :--- |
| Rückenwindgrenze beim Start | Die Rückenwindkomponente beim Start überschritt die veröffentlichte Grenze des Flugzeugs. |
| Rückenwindgrenze bei der Landung | Die Rückenwindkomponente bei der Landung überschritt die veröffentlichte Grenze des Flugzeugs. |
| Seitenwindgrenze beim Start | Die Seitenwindkomponente beim Start überschritt die veröffentlichte Grenze des Flugzeugs. |
| Seitenwindgrenze bei der Landung | Die Seitenwindkomponente bei der Landung überschritt die veröffentlichte Grenze des Flugzeugs. |

Gegenwind wird nicht als Rückenwind behandelt. Seitenwind wird als Komponente quer zur Piste gemessen, daher zählen sowohl die Richtung, aus der der Wind weht, als auch die Pistenrichtung. Der Flugbericht zeigt die Wind- und Komponentenwerte, die für die Entscheidung verwendet wurden.

## Bewertung der betrieblichen Einhaltung

Online getrackte Flüge können außerdem gegen betriebliche Grenzen und Verfahren geprüft werden.

Einige betriebliche Prüfungen nutzen nur Simulator-Telemetrie. Andere brauchen einen SimBrief-OFP, weil FlyHub die geplanten Grenzen, den Treibstoff oder die geplante Zeit für diesen Flug kennen muss.

Die betriebliche Einhaltung kann die Endwertung beeinflussen. Der Flugbericht zeigt den Namen des Abzugs, den abgezogenen Betrag und die Telemetriewerte, die FlyHub für die Entscheidung verwendet hat.

### Wann OFP-Daten nötig sind

FlyHub kann OFP-basierte Abzüge nur anwenden, wenn die nötigen SimBrief-Daten vorhanden sind und FlyHub die Einheiten sicher lesen kann.

Der OFP kann in Kilogramm oder Pfund vorliegen. FlyHub rechnet die OFP-Werte um, bevor es sie mit der Simulator-Telemetrie vergleicht.

<Note>
Fehlt FlyHub ein benötigtes OFP-Feld, sind die OFP-Einheiten unklar oder ist die Telemetrieprobe nicht verfügbar, überspringt FlyHub genau diesen Abzug, statt zu raten.
</Note>

OFP-basierte Prüfungen umfassen:

- Maximales Zero-Fuel-Gewicht (ZFW).
- Maximales Startgewicht.
- Maximales Landegewicht.
- Abweichung beim Startkraftstoff.
- Unzureichende Kraftstoffreserven.
- Pünktlichkeit beim Abflug im Karrieremodus.

Nur Telemetrie prüft:

- Rollgeschwindigkeit.

### Maximales Zero-Fuel-Gewicht

Die Prüfung des maximalen Zero-Fuel-Gewichts prüft, ob das Zero-Fuel-Gewicht des Flugzeugs die vom SimBrief-OFP erlaubte Höchstgrenze überschritten hat.

FlyHub prüft dies während des Flugs, wenn Online-Telemetrie verfügbar ist.

Die Prüfung nutzt:

- Die maximale ZFW-Grenze des OFP.
- Das von der Telemetrie gemeldete Zero-Fuel-Gewicht des Flugzeugs.
- Ist das direkte Zero-Fuel-Gewicht nicht verfügbar, kann FlyHub es aus Gesamtgewicht minus Treibstoffgewicht ableiten, wenn diese Werte vorliegen.

Der Flugbericht kann Folgendes zeigen:

- Das beobachtete maximale ZFW aus der Telemetrie.
- Die ZFW-Grenze des OFP.
- Wie weit das Flugzeug über der Grenze lag.
- Wann der maximale Messwert gesehen wurde.
- Wann die Überschreitung zuerst erkannt wurde.

Kleine Rundungsdifferenzen werden ignoriert. FlyHub verwendet eine Toleranz, bevor es einen Abzug anwendet.

### Maximales Startgewicht

Die Prüfung des maximalen Startgewichts prüft, ob das Flugzeug für den Start laut SimBrief-OFP zu schwer war.

FlyHub prüft dies vor dem Start und während der Startphase. Das Startgewicht wird im Reiseflug nicht erneut bewertet.

Liefert SimBrief ein strukturelles maximales Startgewicht, nutzt FlyHub diesen strukturellen Wert. Ist kein struktureller Wert verfügbar, nutzt FlyHub das reguläre maximale Startgewicht des OFP.

Der Flugbericht kann Folgendes zeigen:

- Das von FlyHub beobachtete maximale Startgewicht.
- Das für den Vergleich verwendete maximale Startgewicht des OFP.
- Den Betrag über der Grenze.
- Die UTC-Zeit des maximalen Messwerts.
- Die UTC-Zeit, zu der die Überschreitung erstmals ausgelöst wurde.

### Maximales Landegewicht

Die Prüfung des maximalen Landegewichts prüft, ob das Flugzeug bei der Landung zu schwer war.

FlyHub erfasst das Landegewicht erst nach Hinweisen auf Aufsetzen oder Rollen zum Gate. Es wendet keinen Abzug für das maximale Landegewicht an, nur weil das Flugzeug im Endanflug noch schwer in der Luft ist.

Das Landegewicht kann erfasst werden, wenn:

- Der Flug bereits gestartet ist.
- Das Flugzeug gelandet ist, am Boden steht oder im Rollen zum Gate ist.
- Telemetrie des Gesamtgewichts verfügbar ist.

Liefert SimBrief ein strukturelles Landegewicht oder ein maximales Landegewicht, nutzt FlyHub diesen Wert zuerst. Fehlt ein struktureller Wert, nutzt FlyHub das reguläre maximale Landegewicht des OFP.

Der Flugbericht kann Folgendes zeigen:

- Das nach Landehinweisen beobachtete maximale Landegewicht.
- Das für den Vergleich verwendete maximale Landegewicht des OFP.
- Den Betrag über der Grenze.
- Die UTC-Zeit des maximalen Messwerts.
- Die UTC-Zeit, zu der die Überschreitung erstmals ausgelöst wurde.

### Abweichung beim Startkraftstoff

Die Abweichung beim Startkraftstoff prüft, ob das Flugzeug mit weniger Treibstoff gestartet ist, als der OFP geplant hat.

FlyHub erfasst den Startkraftstoff beim ersten Hinweis auf Start, Steigflug oder Flugbetrieb.

Die Prüfung nutzt das von der Telemetrie gemeldete Treibstoffgewicht des Flugzeugs und vergleicht es mit dem besten verfügbaren Startkraftstoffwert des OFP.

FlyHub sucht den OFP-Wert in dieser Reihenfolge:

1. Mindest-Startkraftstoff.
2. Geplanter Startkraftstoff.
3. Geplanter Tankinhalt minus Rollkraftstoff.

<Note>
Der Abzug gilt nur für zu wenig Treibstoff. FlyHub bestraft nicht, wenn du mehr Treibstoff als den minimalen oder geplanten Startkraftstoff getankt hast.
</Note>

Der Flugbericht kann Folgendes zeigen:

- Tatsächlicher Treibstoff beim Start.
- Vom OFP geforderter Startkraftstoff.
- Die für die Anforderung verwendete OFP-Quelle.
- Das Treibstoffdefizit.
- Die UTC-Zeit, zu der der Startkraftstoff erfasst wurde.

Kleine Rundungs- und Einheitendifferenzen werden ignoriert, bevor ein Abzug angewendet wird.

### Unzureichende Kraftstoffreserven

Die Prüfung unzureichender Kraftstoffreserven prüft, ob bei der Landung genug Reservekraftstoff übrig war.

FlyHub erfasst den Landekraftstoff erst, nachdem das Flugzeug gelandet ist, am Boden steht oder im Rollen zum Gate ist. Dafür nutzt es die Treibstoffgewichts-Telemetrie des Simulators.

Die Prüfung vergleicht den Landekraftstoff mit der strengeren verfügbaren Reserveanforderung:

- Mindestens 90 % der Endreserve des OFP.
- Mindestens 25 Minuten Treibstoff, wenn die Reservezeit des OFP verfügbar ist.

Ist die Endreserve des OFP verfügbar, die Reservezeit aber nicht, kann FlyHub trotzdem die 90-%-Anforderung der Endreserve prüfen. Fehlen die nötigen Reservedaten, wird dieser Abzug übersprungen.

Beispiel:

```text
OFP final reserve: 1003 kg
90% reserve requirement: 903 kg
Landing fuel: 700 kg

Result: insufficient fuel reserves
```

<Warning>
Unzureichende Kraftstoffreserven gilt als schwerwiegendes Kraftstoffmanagement-Problem. Trifft es zu, werden 2.00 Punkte von der Flugwertung abgezogen.
</Warning>

Der Flugbericht kann Folgendes zeigen:

- Landekraftstoff.
- Benötigter Landekraftstoff.
- Endreserve des OFP.
- Geschätzte verbleibende Reserveminuten.
- Die nicht erfüllte Reserveanforderung.

### Rollgeschwindigkeit

FlyHub prüft die Rollgeschwindigkeit beim Rollen zum Start und beim Rollen zum Gate.

Die Prüfung nutzt die Bodengeschwindigkeit, während das Flugzeug am Boden ist.

Die Bewertung beim Rollen zum Start ist auch rund um den Startlauf geschützt. Beschleunigt das Flugzeug deutlich für den Start, behandelt FlyHub diese Geschwindigkeit nicht mehr als Rollgeschwindigkeit, während der Phasendetektor vom Rollen zum Start in den Start übergeht. Wird ein Start abgebrochen und das Flugzeug kehrt in den Rollmodus zurück, wird die normale Überwachung der Rollgeschwindigkeit wieder aufgenommen.

Die Bewertung beim Rollen zum Gate beginnt nicht sofort beim Aufsetzen oder während des schnellen Ausrollens auf der Piste. Nach der Landung wartet FlyHub, bis das Flugzeug einmal auf Rollgeschwindigkeit abgebremst ist, bevor es die Rollgeschwindigkeit beim Rollen zum Gate bewerten kann. So wird normales Ausrollen und Verlassen der Piste nicht als Rollen gewertet.

Der Verstoß beginnt, wenn:

- Das Flugzeug vor dem Startlauf im Rollen zum Start ist oder nach der Verlangsamung nach der Landung im Rollen zum Gate ist.
- Das Flugzeug am Boden ist.
- Die Bodengeschwindigkeit über 32 Knoten liegt.

Der Verstoß endet, wenn:

- Das Flugzeug den Rollmodus zum Start oder zum Gate verlässt.
- Das Flugzeug nicht mehr am Boden ist.
- Die Bodengeschwindigkeit auf 28 Knoten oder darunter fällt.

Die bewertete Rollgrenze liegt bei 30 Knoten. Die Startschwelle von 32 Knoten und die Stoppschwelle von 28 Knoten dienen als Hysterese, um Fehlauslösungen durch kurze Geschwindigkeitsschwankungen zu vermeiden.

FlyHub verlangt mindestens 5 Sekunden über der Auslöseschwelle, bevor der Rollgeschwindigkeits-Abzug greifen kann.

Der Flugbericht kann Folgendes zeigen:

- Höchste während des Rollverstoßes beobachtete Bodengeschwindigkeit.
- Dauer des Rollverstoßes beim Rollen zum Start.
- Dauer des Rollverstoßes beim Rollen zum Gate.
- Abrechenbare Verstoßdauer nach der Schonfrist.
- Die UTC-Zeit, zu der der Verstoß erstmals begann.

### Pünktlichkeit beim Abflug im Karrieremodus

Flüge im Karrieremodus können auf Pünktlichkeit beim Abflug bewertet werden.

FlyHub vergleicht die geplante OUT-Zeit aus SimBrief mit dem tatsächlichen Abflug, den FlyHub erkennt.

Diese Prüfung verwendet immer die echte UTC-Zeit. Sie nutzt nicht die Uhr des Simulators, weil Piloten absichtlich mit einer anderen Tageszeit im Simulator fliegen können.

Die geplante Zeit stammt aus der geplanten OUT-Zeit des SimBrief-OFP, wenn verfügbar. Ist diese nicht verfügbar, kann FlyHub die geschätzte OUT-Zeit des OFP nutzen.

Der tatsächliche Abflug wird erfasst, wenn FlyHub erkennt, dass das Flugzeug das Gate verlässt oder die Abflugbewegung beginnt, etwa mit Schieben vom Gate, Rollen zum Start, Start, Steigflug oder Bodenbewegung bei laufenden Triebwerken.

Abflüge haben ein Zeitfenster von 15 Minuten vor und nach der OFP-OUT-Zeit.

Verlässt du mehr als 15 Minuten vor oder nach der OFP-OUT-Zeit, wertet FlyHub nur die vollen Minuten jenseits dieser Toleranz mit 0.05 Punkten pro Minute.

Der Abzug für Pünktlichkeit beim Abflug ist auf 2.50 Punkte begrenzt.

Beispiel:

<CodeGroup>
```text Pünktlich
Planned OUT: 1930Z
Actual departure: 1944Z
Deviation: 14 minutes
Scored minutes: 0 minutes
Penalty: 0.00 points
```

```text Spät
Planned OUT: 1930Z
Actual departure: 1946Z
Late departure: 16 minutes
Scored minutes: 1 minute
Penalty: 0.05 points
```

```text Früh
Planned OUT: 1930Z
Actual departure: 1914Z
Early departure: 16 minutes
Scored minutes: 1 minute
Penalty: 0.05 points
```
</CodeGroup>

Der Flugbericht kann Folgendes zeigen:

- Geplante OUT-Zeit in UTC.
- Tatsächliche Abflugzeit in UTC.
- Ob der Abflug früh oder spät war.
- Gesamtminuten neben dem Plan.
- Gewertete Minuten nach dem 15-Minuten-Fenster.
- Abzug pro Minute.
- Maximaler Abzug für Pünktlichkeit beim Abflug.

<Info>
Dieser Abzug gilt nur im Karrieremodus. Er betrifft kein reguläres Tracking im Freien Flug.
</Info>

### Betriebliche Ereignismarker

Betriebliche Abzüge können Ereignismarker auf der Flugbuchkarte erzeugen.

Marker zeigen den ersten Punkt, an dem ein Abzug erfasst wurde. Sie werden nicht bei jeder Telemetrieprobe neu erzeugt.

FlyHub kann diese betrieblichen Markertypen erzeugen:

| Marker | Wann er erscheint |
| :--- | :--- |
| Gewichtsüberschreitung | Erste bestätigte Überschreitung von ZFW, Startgewicht oder Landegewicht. |
| Startkraftstoff | Erster bestätigter Startkraftstoffmangel. |
| Rollgeschwindigkeit | Erste bestätigte Verletzung der Rollgeschwindigkeit nach der Schonfrist. |
| Kraftstoffreserve | Punkt bei der Landung oder beim Rollen zum Gate, an dem unzureichende Reserven bestätigt werden. |
| Abflugzeit | Karriere-Abflugpunkt, an dem geplante OUT-Zeit und tatsächlicher Abflug so weit auseinanderliegen, dass ein Abzug entsteht. |
| Flugzeuggrenze | Erste bestätigte Verletzung einer Klappen-, Konfigurations-, Heckaufschlag-, Flügel-/Gondel-Aufschlag-, Rücken- oder Seitenwindgrenze. |

Bei Gewichtsabzügen zeigt der Marker, wann die Überschreitung erstmals registriert wurde. Der endgültige Flugbericht kann den maximalen Telemetriewert zeigen, der tatsächlich gewertet wurde. Beides kann sich unterscheiden, wenn das Flugzeug nach dem ersten Auslösen noch schwerer wurde.

Jeder betriebliche Markertyp wird pro anwendbarer Regel für einen Flug nur einmal erzeugt. Ein Flug kann also einen Marker für das maximale ZFW, einen für das maximale Startgewicht und einen für das maximale Landegewicht haben, aber er erzeugt nicht jede Sekunde einen neuen Marker, solange das Gewicht überschritten ist.

## Bewertung der Lichter

FlyHub prüft bei Online-Tracking gängige Lichtverfahren des Flugzeugs.

| Licht | Erwartetes Verhalten |
| :--- | :--- |
| Beacon (Rundumlicht) | Sollte an sein, während die Triebwerke laufen und beim Schieben vom Gate. |
| Strobe (Blitzlicht) | Sollte an sein, während des Flugs und bei Pistenbetrieb. |
| Navigationslichter | Sollten während des Flugbetriebs an sein. |

Ist ein vorgeschriebenes Licht während eines überwachten Zeitraums aus, zeichnet FlyHub die Dauer des Verstoßes auf und wendet einen Abzug an. Längere Verstöße sind meist schlimmer als kurze Fehler.

## Bewertung des Fahrwerks

Das Fahrwerksverfahren wird bei Online-Flügen bewertet, wenn Fahrwerksdaten verfügbar sind.

FlyHub kann Abzüge vergeben für:

- Einfahren des Fahrwerks zu spät nach dem Abheben.
- Flug mit ausgefahrenem Fahrwerk über sicheren Grenzen, wenn eine Fahrwerks-Überschreitung erkannt wird.
- Landung mit eingefahrenem Fahrwerk.

Fahrwerksabzüge werden im Flugbericht angezeigt, sobald FlyHub das Problem erkennt.

## Bewertung des Höhenmessers

FlyHub prüft den Höhenmesser bei Online-Tracking, um zu bestätigen, dass das Flugzeug eine sinnvolle Druckeinstellung verwendet.

Die Prüfung erfolgt normalerweise rund um:

- Start.
- Endgültiges Aufsetzen.

FlyHub vergleicht die Höhenmessereinstellung des Flugzeugs mit der besten verfügbaren Umgebungsdruckquelle. Dazu zählen Simulator-Wetter und VATSIM-METAR-Daten, wenn verfügbar.

Die übliche Toleranz liegt bei etwa **2 hPa** bzw. etwa **0.059 inHg**.

Liegt der Höhenmesser während des überwachten Zeitfensters außerhalb der Toleranz, kann FlyHub einen Höhenmesser-Abzug anwenden. Der Flugbericht kann die eingestellte Druckeinstellung, den erwarteten Druck, die verwendete Quelle und die Abweichung zeigen.

## Bewertung stabiler Anflug

FlyHub überwacht den Endanflug, besonders unterhalb von etwa 1000 Fuß AGL.

Abzüge für instabilen Anflug können durch anhaltende Probleme ausgelöst werden, etwa:

- Übermäßige Vertikalgeschwindigkeit.
- Übermäßige Querlage.
- Übermäßige Nicklage.
- Geschwindigkeitsabweichung.
- Wiederholte oder starke Instabilität kurz vor der Landung.

Eine einzelne kleine Korrektur sollte nicht wie ein anhaltend instabiler Anflug behandelt werden. FlyHub sucht nach bedeutender Instabilität über den überwachten Teil des Anflugs.

## Leichtflugzeuge

Leichtflugzeuge werden anders geflogen als Verkehrsflugzeuge, deshalb gelten für sie eigene Regeln. Sie gelten im Freien Flug, im Karrieremodus und in Virtuellen Airlines für leichte Typen wie C172, PA28, SR22, DA40, DA42, DA62, Bonanza, Baron, TBM, King Air 350 und PC-6.

| Regel | Leichtflugzeuge | Verkehrsflugzeuge |
| --- | --- | --- |
| Stabiler Anflug | Überwacht ab 500 Fuß über der Piste. | Überwacht ab 1.000 Fuß. |
| Bester Aufsetzpunkt | Irgendwo zwischen den Pistennummern und dem ersten Drittel der Piste, bis etwa 450 m hinein. | Rund um die Aufsetzzonenmarkierungen. |
| Lange Landung | Erst nach der Hälfte der Piste oder mit weniger als 450 m verbleibender Piste, je nachdem, was zuerst eintritt. | Hinter der Aufsetzzone. |

Auf einer kurzen Piste wird ein Leichtflugzeug nie strenger bewertet, als ein Verkehrsflugzeug bewertet würde.

## Bounce-Bewertung

FlyHub kann Bounces bei der Landung erkennen, wenn die Telemetrie zeigt, dass das Flugzeug aufsetzt, wieder abhebt und erneut aufsetzt.

Bounce-Abzüge hängen davon ab, wie viele Bounces erkannt wurden und wie schwer die Landesequenz war. Ein Bounce kann die Endwertung senken, auch wenn das erste Aufsetzen akzeptabel aussah.

## Crash-Erkennung

<Warning>
Die Crash-Erkennung setzt Flugwertung und XP auf 0.
</Warning>

FlyHub kann einen Flug als Absturz werten, wenn die Landungs- oder Flugdaten schweres, unsicheres Verhalten zeigen, etwa:

- Extrem harter Aufprall.
- Extreme Sinkrate beim Aufsetzen.
- Querlage über 20° beim Bodenkontakt.
- Nicklage über +20° oder unter -3° beim Bodenkontakt. Eine Nicklage unter -3° wird als **Landung mit dem Bugrad zuerst** gemeldet.
- Positive Vertikalgeschwindigkeit beim Bodenkontakt.
- Schwere Fluglage beim Aufsetzen.
- Absturzsignale des Simulators.
- Andere Telemetrie, die zeigt, dass das Flugzeug keinen sicheren Flug abgeschlossen hat.

Wird ein Absturz erkannt, zeigt der Flugbericht das Absturzergebnis, statt den Flug als normale Landung mit niedriger Wertung zu behandeln.

## Betrug und ungültige Telemetrie

FlyHub kann Telemetrie erkennen, die physikalisch nicht plausibel ist.

Beispiele:

- Slew-Verhalten (schnelles Verschieben der Position).
- Teleportieren.
- Große Positionssprünge, die sich nicht normal fliegen lassen.
- Telemetrie-Manipulation, die die Strecke unmöglich macht.

Betrugserkennung kann die Wertung auf 0 setzen und die XP für den Flug entfernen.

## Ausgleich bei schwierigen Bedingungen

Manche Flüge sind schwerer als andere. FlyHub erfasst die Bedingungen beim Aufsetzen und wendet begrenzte Nachsicht bei der Landung an, wenn eine der folgenden Bedingungen erkannt wird:

- Eine Seitenwindkomponente von 10 Knoten oder mehr.
- Eine Gegenwindkomponente von 15 Knoten oder mehr.
- Eine nasse, pfützige, verschneite oder vereiste Piste, wenn der Simulator Telemetrie zur Pistenoberfläche liefert.
- Ein aktives Windscherfenster.

Unter normalen Bedingungen bleibt die volle Toleranz für die Mittellinie bei 4 Metern. Unter schwierigen Bedingungen steigt sie auf 8 Meter. Die Bewertungsbereiche der Landung werden außerdem etwas nachsichtiger: Eine Landung bleibt im Bereich Sehr gut bis 1.50 G statt 1.40 G, und im Bereich Gut bis 1.80 G statt 1.70 G. Die gemessene Touchdown-G-Kraft ändert sich nicht; nur der Bewertungsbereich wird angepasst.

Der Mittellinienabzug wird nur oberhalb der anwendbaren Toleranz berechnet und ist begrenzt. Ein aktives Windscherfenster unterdrückt den Präzisionsabzug für die Mittellinie vollständig. Fehlende Simulatordaten lösen keine Erkennung schwieriger Bedingungen aus.

Im Flugbericht nennt ein Bedingungsbanner in einfachen Worten, was die Landung erschwert hat, etwa Seitenwind, Windscherung oder eine rutschige Piste. Wurde Nachsicht angewendet, steht dort **Einfachere Bewertung** und die breitere Toleranz für die Mittellinie, die erlaubte festere Aufsetzgrenze und die gesparten Punkte. War deine Landung ohnehin sauber, steht dort, dass keine Hilfe nötig war. Die Rohdaten zu Wind, Pistenoberfläche und Auslösern stehen unter **Technische Daten**.

<Note>
Das entschuldigt kein unsicheres Fliegen. Pistenverlassen, Überrollen, Schäden am Flugzeug, Abstürze und Verletzungen der Windgrenzen des Flugzeugs werden weiterhin normal bewertet.
</Note>

## Überprüfung der Online-Tracking-Wertung

Öffne nach einem Online-Flug den Flugeintrag aus deinem Flugbuch, um die Wertung zu prüfen.

Du kannst prüfen:

- Endwertung.
- Ursprüngliche Landungswertung.
- Verdiente XP.
- Touchdown-G-Kraft.
- Touchdown-Vertikalgeschwindigkeit.
- Abzüge und Boni.
- Start- und Landeanalyse der Piste.
- Ereignismarker.
- Telemetriegrafiken.
- Aufgezeichneter Flugpfad.

Siehe [Dein Profil und Flugbuch](/de/profile-logbook), um zu erfahren, wie du einen Flugeintrag öffnest.

## Offline-Bewertung

Manuell und Offline-Modus ist für Konsolenpiloten, Simulator-Setups ohne Telemetrie oder Nutzer gedacht, die kein Live-Tracking des Simulators nutzen wollen.

Offline-Flüge werden nicht wie Online-Telemetrieflüge bewertet, weil FlyHub den vollständigen Flugpfad, den Flugzustand, Lichter, Fahrwerk, Höhenmesser, G-Kraft oder Pistenausrichtung nicht direkt verifizieren kann.

Stattdessen nutzt die Offline-Bewertung:

- Pflicht-Check-ins während des Flugs.
- Pflicht-Checkpoints der Strecke, wenn der Flugtyp sie vorsieht.
- Eingaben im abschließenden Debriefing.
- Vom Nutzer gewählte Landequalität.
- Gemeldete Probleme wie instabiler Anflug oder andere Schwierigkeiten.
- Flugzeit und Plausibilität der Strecke.
- Pünktlichkeit.
- Vertrauenswert.

### Offline-Check-ins zählen

Offline-Flüge werden nicht erst am Ende eingetragen.

Du sollst den Flug in FlyHub durchlaufen und die Pflicht-Check-ins während des Flugs abschließen. Je nach Flug kann das Folgendes umfassen:

- Vorflug.
- Schieben vom Gate oder Abflugvorbereitung.
- Start.
- Checkpoints unterwegs.
- Landung.
- Geparkt oder abgeschlossen.

Fehlende Check-ins, unrealistische Zeitangaben oder das Überspringen des erwarteten Ablaufs können Vertrauen und XP senken.

### Offline-Debriefing

Am Ende eines Offline-Flugs fragt FlyHub nach den Debriefing-Informationen, die es zur Bewertung braucht.

Dazu kann Folgendes gehören:

- Tatsächliche Flugzeit.
- Landequalität.
- Betriebliche Probleme.
- Weitere Angaben, die der Flugablauf verlangt.

<Warning>
Das Debriefing sollte zu dem passen, was wirklich passiert ist. Ein perfektes Debriefing bei jedem Flug schützt die Wertung nicht automatisch, wenn Zeitablauf, Checkpoints oder Plausibilität der Strecke nicht stimmen.
</Warning>

### Offline-XP-Multiplikator

Offline-Flüge nutzen aus Fairnessgründen einen reduzierten XP-Multiplikator.

Der Multiplikator wird beeinflusst von:

- Deinem Offline-Vertrauenswert.
- Ob die Check-ins ordnungsgemäß abgeschlossen wurden.
- Ob die Flugzeit plausibel ist.
- Ob der Streckenfortschritt Sinn ergibt.
- Pünktlichkeit.
- Qualität des Debriefings.

Offline-Flüge mit höherem Vertrauen können mehr XP verdienen als solche mit niedrigem Vertrauen, aber Offline-XP bleiben immer unter einem vollständig verifizierten Online-Flug begrenzt.

Siehe [Manuell und Offline-Modus](/de/manual-mode) für die Schritt-für-Schritt-Anleitung zum Offline-Tracking.

## SimRate und Zeitkompression

FlyHub kann XP verringern, wenn ein Flug deutlich schneller als erwartet abgeschlossen wird.

Bei Online-Flügen mit genügend Planungsdaten vergleicht FlyHub:

- Geplante Zeit in der Luft.
- Tatsächliche Zeit in der Luft.

Ist die tatsächliche Zeit in der Luft zu kurz, behandelt FlyHub den Flug als zeitkomprimiert und reduziert die XP. Je stärker die Zeitkompression, desto größer die Kürzung.

Diese Prüfung soll die XP zwischen Piloten fair halten, die die Strecke normal fliegen, und Piloten, die sie durchrasen.

## Netzwerkbonus

FlyHub kann einen Bonus von +10 % XP für verifizierte VATSIM- oder IVAO-Flüge vergeben.

Um den Bonus zu erhalten:

- Trage deine VATSIM-CID oder IVAO-VID in den Einstellungen ein.
- Fliege online in diesem Netzwerk.
- Stelle sicher, dass FlyHub dein Netzwerkkonto dem Flug zuordnen kann.
- Bleibe mindestens 80 % des Flugs verbunden.

Fehlt die Netzwerk-ID, ist sie falsch oder warst du nicht lange genug online, gilt der Bonus unter Umständen nicht.

## Ränge

XP erhöhen deinen Pilotenrang im Freien Flug.

| Rang | Benötigte XP |
| :--- | :--- |
| Kadett | 0 |
| Junior Erster Offizier | 2.500 |
| Erster Offizier | 7.500 |
| Senior Erster Offizier | 17.500 |
| Junior Kapitän | 35.000 |
| Kapitän | 65.000 |
| Senior Kapitän | 115.000 |
| Trainingskapitän | 190.000 |
| Chefpilot | 300.000 |
| Flottenkapitän | 475.000 |
| Legende | 750.000+ |

Ränge werden in deinem Profil angezeigt und können auch Abzeichen, die Profilanzeige und den Community-Status beeinflussen.

## Häufige Bewertungsfehler

Diese sind die häufigsten Gründe, warum ein Flug niedriger bewertet wird als erwartet:

- Weich landen, aber zu weit hinten auf der Piste.
- Schweben, um eine sanfte Landung zu erreichen.
- Außermittig aufsetzen.
- Die Piste beim Ausrollen verlassen.
- Beacon, Strobe oder Navigationslichter vergessen.
- Das Fahrwerk nach dem Start zu lange ausgefahren lassen.
- Mit einem Flugzeuggewicht über den OFP-Grenzen starten.
- Mit weniger Treibstoff starten, als der OFP verlangt.
- Bei der Landung unter die Reservekraftstoff-Anforderung des OFP fallen.
- Beim Rollen zum Start oder zum Gate zu schnell rollen.
- Im Karrieremodus zu früh oder zu spät abfliegen.
- Einen instabilen Anflug unter 1000 Fuß AGL fliegen.
- Die Landung prellen (Bounce).
- Den falschen Höhenmesser einstellen.
- SimRate nutzen oder die Strecke unrealistisch schnell abschließen.
- Offline-Check-ins vergessen.
- Offline-Debriefing-Daten eintragen, die nicht zu Strecke oder Zeitablauf passen.

<Tip>
Am besten verbesserst du deine Wertung, indem du das Verfahren sauber durchfliegst: den Flug planen, den richtigen Tracking-Modus nutzen, stabil fliegen, die Flugzeugsysteme steuern, in der Aufsetzzone landen, auf der Piste bleiben und den Flugbericht danach prüfen.
</Tip>

## Verwandte Seiten

<CardGroup cols={2}>
  <Card title="Profil und Logbuch" icon="book-open" href="/de/profile-logbook">
    Öffne einen Flugeintrag und prüfe seinen Bericht.
  </Card>
  <Card title="Manueller und Offline-Modus" icon="clipboard-check" href="/de/manual-mode">
    Offline-Tracking und Check-ins Schritt für Schritt.
  </Card>
  <Card title="Bestenliste" icon="trophy" href="/de/leaderboard">
    Sieh, wo deine XP und Wertungen stehen.
  </Card>
  <Card title="SimBrief-OFP" icon="file-text" href="/de/simbrief-ofp-generation">
    Erstelle den OFP für die Gewichts- und Kraftstoffprüfungen.
  </Card>
</CardGroup>
