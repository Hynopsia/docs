---
title: "Aktiver Flug"
description: "Auf der Seite Aktiver Flug bereitest du einen gebuchten FlyHub-Flug vor, reichst deinen Flugplan ein, verfolgst ihn und verwaltest ihn."
icon: "gauge"
sidebarTitle: "Aktiver Flug"
---

Die Seite Aktiver Flug ist der Ort, an dem du den Flug verwaltest, den du gleich fliegst oder gerade verfolgst.

Hier prüfst du die Route, reichst deinen Flugplan ein, verbindest die Telemetrie, liest das OFP, wechselst vor dem Dispatch das Flugzeug, machst dir Notizen, startest das Tracking und beendest oder abbrichst den Flug.

<Frame>
  ![Seite Aktiver Flug](/images/Screenshot-2026-05-02-203247.png)
</Frame>

## Wann du Aktiver Flug nutzt

Öffne Aktiver Flug, nachdem du einen gebuchten Flug unter Meine Flüge hast.

Du erreichst die Seite über:

- Meine Flüge.
- Einer gebuchten Flugplan-Route.
- Einer Buchung einer historischen Route.
- Einem manuellen Flug.
- Einer VIP-Buchung.
- Einer Tour-Etappe.

Die Seite ändert sich je nach Flugtyp, danach, ob schon ein OFP erstellt wurde, und ob das Tracking schon läuft.

## Flugkopf

Oben auf der Seite stehen die wichtigsten Flugdaten.

Dazu gehören:

- Airline oder Betreiber.
- Flugnummer.
- Abflughafen.
- Zielflughafen.
- Flugzeugtyp.
- Flugzeugkennung, wenn verfügbar.
- Aktuelle Tracking-Aktionen.

Nutze diesen Bereich, um vor dem Start zu prüfen, dass du den richtigen Flug geöffnet hast.

## Abflug- und Ankunftsinformationen

Die Abflug- und Ankunftsbereiche zeigen die wichtigsten Flughafen- und Zeitangaben.

Dazu gehören:

- Abflugzeit in Zulu.
- Ankunftszeit in Zulu.
- Terminal.
- Gate.
- Abflughafen.
- Zielflughafen.

Nutze diese Angaben, um deinen Simulatorflug einzurichten, den richtigen Flughafen auszuwählen und die Route vorzubereiten.

Wenn Terminal- oder Gate-Informationen vorhanden sind, zeigt FlyHub sie hier an, damit du am richtigen Ort startest und parkst.

<Note>
Nicht jeder Flug hat Gate- und Terminalinformationen.
</Note>

## Externe Flugtools

Die Seite Aktiver Flug enthält Schnellschaltflächen für externe Flugdienste.

Je nach Flug siehst du vielleicht Schaltflächen für:

- FlightAware.
- VATSIM.
- IVAO.
- PilotEdge.

### FlightAware

Nutze FlightAware, wenn du reale Flugdaten zur Route oder Flugnummer prüfen möchtest.

Das ist hilfreich, um Zeiten, Routenkontext oder reale Betriebsdetails zu vergleichen, sofern verfügbar.

### VATSIM

Nutze VATSIM, um einen Flugplan für das Online-Fliegen bei VATSIM einzureichen oder vorzubefüllen.

Prüfe vor dem Einreichen Flugzeug, Route, Abflug, Ziel, Rufzeichen und Bemerkungen.

### IVAO

Nutze IVAO, um einen Flugplan für IVAO einzureichen oder vorzubefüllen.

Prüfe Route und Flugzeugdaten, bevor du absendest.

### PilotEdge

Nutze PilotEdge, wenn du bei PilotEdge fliegst und den Flug für dieses Netzwerk einreichen oder vorbereiten möchtest.

<Warning>
Diese Schaltflächen sind Abkürzungen. Prüfe die Angaben immer, bevor du etwas an ein Online-Netzwerk sendest.
</Warning>

## Flugzeug wechseln

Auf der Seite Aktiver Flug kannst du das Flugzeug für die Buchung wechseln, bevor der Flug abgefertigt wird.

Nutze Flugzeug wechseln, wenn:

- Du eine Route mit mehreren gültigen Flugzeugoptionen gebucht hast.
- Du das falsche Flugzeug ausgewählt hast.
- Du einen anderen kompatiblen Flugzeugtyp fliegen möchtest.
- Du das Flugzeug angleichen musst, das in deinem Simulator tatsächlich geladen ist.

<Warning>
Flugzeugwechsel sind nur vor bestimmten Schritten möglich.

Sobald ein OFP erstellt oder importiert wurde, sperrt FlyHub das Flugzeug möglicherweise, weil Routenplanung, Gewichte, Treibstoff und flugzeugspezifische Daten bereits an dieses Flugzeug gebunden sind.

Wenn du das Flugzeug danach wechseln musst, musst du je nach Flugtyp eventuell die Flugplanungsdaten aktualisieren oder neu erstellen.
</Warning>

## Telemetrie-Verbindung

Der Bereich Telemetrie zeigt, ob FlyHub mit deinem Simulator verbunden ist.

Beim PC-Tracking bestätigst du hier, dass FlyHub Simulatordaten lesen kann.

Du siehst möglicherweise einen Telemetrie-Anbieter wie:

- SimConnect für Microsoft Flight Simulator.
- X-Plane-Plugin-Telemetrie für X-Plane.

Der Verbindungsstatus zeigt, ob die Telemetrie verbunden oder getrennt ist.

Ist die Telemetrie getrennt, nutze die Schaltfläche Verbinden.

Bevor du das Online-Tracking startest, stelle sicher, dass:

- Der Simulator läuft.
- Das richtige Flugzeug geladen ist.
- Die FlyHub-Desktop-App geöffnet ist.
- Die Simulatorverbindung funktioniert.
- Das X-Plane-Plugin installiert ist, falls du X-Plane nutzt.
- SimConnect verfügbar ist, falls du Microsoft Flight Simulator nutzt.

<Warning>
Ist die Telemetrie nicht verbunden, kann FlyHub den Flug nicht online verfolgen.
</Warning>

Eine vollständige Erklärung der Tracking-Optionen findest du unter [Tracking-Methoden](/de/tracking-methods), [Online-Tracking](/de/online-tracking) und [Manueller und Offline-Modus](/de/manual-mode).

## Kabinendurchsagen

FlyHub Desktop kann während eines aktiven Flugs automatisch Kabinendurchsagen abspielen.

Nutze das Panel Kabinendurchsagen in der Seitenleiste von Aktiver Flug, um das Audiogerät auszuwählen, Soundpakete auszuwählen oder zu scannen, Durchsagen manuell abzuspielen, Flugphasen zu erzwingen, das Auslöseverhalten anzupassen und die GSX-Integration für MSFS zu aktivieren.

Für die Einrichtung, Regeln für eigene Paketordner, benötigte Dateinamen, die Nutzung im Overlay und jede Einstellung der Seitenleiste siehe [Kabinendurchsagen](/de/cabin-announcements).

## Operationeller Flugplan

Der Bereich OFP zeigt das Briefing für den Flug.

Nutze das OFP, um den Flug vor dem Abflug vorzubereiten.

Das OFP kann Folgendes enthalten:

- Routenzusammenfassung.
- Treibstoffplanung.
- Routing.
- Auswirkungen auf den Flug.
- Zeiten und Gewichte.
- Flugprotokoll.
- Wind-Informationen.
- Pistenanalyse.
- Wetter am Flughafen.
- NOTAM-Informationen.
- Firmen-NOTAMs, wenn verfügbar.

Das OFP wird aus den Flugdaten und dem gewählten Flugzeug erstellt.

Prüfe es vor dem Start, damit du Route, Treibstoff, Reiseflugplanung und die erwartete Dauer verstehst.

<Tip>
Wenn du für das aktive Flugzeug eigene SimBrief-Flugzeugprofile gespeichert hast, fragt FlyHub vor der OFP-Erstellung, welches Profil verwendet werden soll. Wähle Default, um den normalen ICAO-Typ des Flugzeugs zu verwenden, oder ein gespeichertes Profil, um dessen SimBrief-Interne-ID zu nutzen.

Die Einrichtung beschreibt [SimBrief-Benutzerdefinierte Flugzeugprofile](/de/simbrief-custom-profiles).
</Tip>

## OFP neu laden

Nutze OFP neu laden, wenn FlyHub den operationellen Flugplan neu erstellen soll.

Das ist hilfreich, wenn:

- Das OFP fehlt.
- Das OFP nicht geladen werden konnte.
- Du Planungsdaten geändert hast, bevor das OFP gesperrt wurde.
- Du das Dispatch-Paket neu erstellen möchtest.

Wenn Flugzeug oder Route bereits gesperrt sind, sind manche Änderungen nicht mehr möglich.

## OFP-Einheiten

Das OFP kann deine gewählten Einheiten verwenden.

Treibstoff und Gewicht werden zum Beispiel je nach deiner SimBrief-/FlyHub-Einheiteneinstellung in Kilogramm oder Pfund angezeigt.

Deine Standard-SimBrief-Einheiten änderst du in den Einstellungen.

## OFP-Gliederung

Die Gliederung links ermöglicht es, schnell zu einzelnen OFP-Abschnitten zu springen.

Nutze sie, wenn du nur einen bestimmten Teil des Briefings brauchst, zum Beispiel:

- Zusammenfassung und Treibstoff.
- Routing.
- Zeiten und Gewichte.
- Flugprotokoll.
- Wind-Informationen.
- Pistenanalyse.
- Wetter.
- NOTAMs.

Das ist bei langen OFPs hilfreich, wenn das Durchscrollen des gesamten Dispatch-Pakets zu lange dauern würde.

## OFP-Zoom

Mit den Zoom-Reglern änderst du die Textgröße des OFP.

Nutze das, wenn das OFP auf deinem Bildschirm zu klein oder zu groß ist.

Besonders hilfreich ist das bei kleineren Monitoren oder hochauflösenden Bildschirmen.

## Notizblock

<Frame>
  ![Screenshot 2026 05 02 205343](/images/Screenshot-2026-05-02-205343.png)
</Frame>

Die Schaltfläche Notizblock öffnet ein Notizfeld für den Flug.

Nutze den Notizblock, um alles festzuhalten, was du während des Flugs behalten möchtest.

Beispiele:

- ATC-Freigaben.
- Zugewiesene Piste.
- Änderungen bei SID oder STAR.
- Reiseflughöhe.
- Stufenweise Steigflüge.
- Treibstoffnotizen.
- Anweisungen für VATSIM, IVAO oder PilotEdge.
- Persönliche Erinnerungen.
- Notizen zum Anflugbriefing.

Der Notizblock soll dir helfen, kurze Betriebsnotizen festzuhalten, ohne die Seite Aktiver Flug zu verlassen.

## Tracking starten

Nutze Tracking starten, wenn du bereit bist, den Flug in FlyHub zu beginnen.

Bevor du auf Tracking starten klickst, prüfe:

- Der richtige Flug ist geöffnet.
- Das richtige Flugzeug ist ausgewählt.
- Dein Simulator läuft.
- Die Telemetrie ist verbunden, wenn du das Online-Tracking nutzt.
- Das OFP ist bereit, falls du es verwenden willst.
- Du bist am richtigen Abflughafen.
- Du bist bereit, den Flugablauf zu beginnen.

Nach dem Start zeichnet FlyHub den Flug entsprechend dem gewählten Tracking-Modus auf.

Beim Online-Tracking zeichnet FlyHub die Telemetriedaten des Simulators auf.

Beim Offline-/manuellen Tracking folgt FlyHub stattdessen dem manuellen Check-in-Ablauf.

## Während des Flugs

Während der Flug aktiv ist, kann FlyHub den Fortschritt je nach Tracking-Modus verfolgen oder anzeigen.

Beim Online-Tracking kann FlyHub Folgendes aufzeichnen:

- Position.
- Höhe.
- Bodengeschwindigkeit.
- Vertikalgeschwindigkeit.
- Kurs.
- Flugzeugzustand.
- Flugphasen.
- Start.
- Landung.
- Aufsetzdaten.
- Telemetrie-Ereignisse.
- Bewertungsrelevante Ereignisse.

Diese Daten werden später für den Flugbericht, den Logbucheintrag, die Wertung, XP, die Telemetrie-Diagramme und die Kartenauswertung verwendet.

## Konsole und manueller Offline-Modus

Wenn du auf Xbox oder PlayStation fliegst oder keine Telemetrie nutzen möchtest, wähle beim Start des Flugs Offline.

Offline-Flüge nutzen die Seite Aktiver Flug als manuellen Missions-Tracker.

Trage während des Flugs die erforderlichen Check-ins ein, sobald sie erreicht sind:

- Preflight.
- Pushback oder Abflugvorbereitung.
- Start.
- Erforderliche Routen-Checkpoints.
- Landung.
- Geparkt oder abgeschlossen.

Nachdem der Check-in Geparkt gespeichert wurde, öffnest du das Debriefing und trägst das Endergebnis, die Landequalität und eventuelle Probleme ein.

Offline-Flüge werden anhand deiner Check-ins und des Debriefings protokolliert und bewertet. Offline-XP richten sich nach Vertrauenswürdigkeit, Plausibilität, Pünktlichkeit und gemeldeten Problemen.

## Flug beenden

Ist der Flug abgeschlossen, speichert FlyHub das Ergebnis und erstellt einen Logbucheintrag.

<Tabs>
  <Tab title="Online-Tracking">
    <Steps>
      <Step title="Landen und zur Parkposition rollen">
        Lande, rolle zur Parkposition und führe dein übliches Herunterfahren oder den Ankunftsablauf durch.
      </Step>
      <Step title="Flug schließen">
        Nutze die Aktion **Flug schließen** oder **Flug beenden**, wenn FlyHub dazu auffordert, und bestätige den Abschluss.
      </Step>
      <Step title="FlyHub speichert das Ergebnis">
        FlyHub berechnet die Wertung, speichert den Logbucheintrag und aktualisiert die XP.
      </Step>
    </Steps>
  </Tab>
  <Tab title="Offline-Tracking">
    <Steps>
      <Step title="Check-ins eintragen">
        Trage die erforderlichen Check-ins während des Flugs ein und speichere dann den Check-in Geparkt oder abgeschlossen.
      </Step>
      <Step title="Debriefing ausfüllen">
        Öffne das Debriefing und trage die Landequalität und eventuelle Probleme ein.
      </Step>
      <Step title="Prüfen und absenden">
        Prüfe die angezeigten Offline-XP- oder Plausibilitätswarnungen und sende dann das Debriefing ab.
      </Step>
    </Steps>
  </Tab>
</Tabs>

Nachdem der Flug gespeichert wurde, kannst du den Flugeintrag aus deinem Logbuch öffnen und prüfen:

- Wertung.
- XP.
- Landedaten.
- Strafen.
- Telemetrie.
- Kartenpfad.
- Ereignismarkierungen.
- Flugdetails.

## Flug abbrechen

Nutze Flug abbrechen nur, wenn du den aktiven Flug stornieren musst.

Das ist hilfreich, wenn:

- Du den falschen Flug gestartet hast.
- Du die falsche Buchung ausgewählt hast.
- Du vor dem Abflug stoppen musst.
- Du den Flug nicht mehr fortsetzen möchtest.

<Warning>
Einen Flug abzubrechen ist etwas anderes, als ihn zu beenden. Beende den Flug nur, wenn du ihn tatsächlich abgeschlossen hast.
</Warning>

## Flugwiederherstellung nach einem Absturz

Wenn dein Simulator mitten im Flug abstürzt oder sich schließt:

<Steps>
  <Step title="FlyHub wieder öffnen">
    Öffne FlyHub so schnell wie möglich wieder.
  </Step>
  <Step title="Auf Flug wiederherstellen klicken">
    Suche auf dem Dashboard oder unter Meine Flüge die Schaltfläche **Flug wiederherstellen** und klicke darauf, um den Wiederherstellungsablauf zu öffnen. FlyHub stellt die letzte bekannte Flugposition und den Zustand wieder her, wenn ein Wiederherstellungs-Snapshot verfügbar ist.
  </Step>
  <Step title="Simulator angleichen">
    Lade dasselbe Flugzeug im Simulator. Stelle Treibstoff und Zuladung so genau wie möglich auf die Werte ein, die FlyHub anzeigt.
  </Step>
  <Step title="Absetzen und weiterfliegen">
    Setze das Flugzeug an der wiederhergestellten Position ab, oder so nah dran, wie es dein Simulator erlaubt. Setze den Flug fort und beende ihn normal.
  </Step>
</Steps>

<Warning>
Die Wiederherstellung erscheint nur, wenn FlyHub genug Telemetrie hatte, um einen Wiederherstellungs-Snapshot zu speichern. Wiederherstellungs-Snapshots laufen nach 6 Stunden ab.
</Warning>

<Info>
Zeit, in der der Simulator nicht lief, zählt nicht als Flugzeit. Jeder Abschnitt von mehr als 5 Minuten ohne Telemetrie, etwa die Zeit zwischen Absturz und Wiederherstellung, wird aus der protokollierten Blockzeit herausgerechnet. Nach einer Wiederherstellung pausiert die Wertung kurz, während du das Flugzeug stabilisierst.
</Info>

Die vollständige Schritt-für-Schritt-Anleitung findest du unter [Wiederherstellungs-Assistent](/de/recovery-wizard).

## Overlay in der Desktop-App

Wenn du es in den Einstellungen aktivierst, kann das Simulator-Overlay im Simulatorfenster erscheinen.

Das Overlay kann Folgendes anzeigen:

- Tracking-Status.
- Rückmeldung zur Landung.
- Aufsetzdaten.
- Aufforderung zum Schließen des Flugs nach der Ankunft.

Nutze das Overlay, wenn du den Flug beenden möchtest, ohne das Simulatorfenster zu verlassen.

Die Einrichtung beschreibt die Seite [Simulator-Overlay](/de/simulator-overlay).

## Häufige Fehler

- Tracking starten, bevor der Simulator verbunden ist.
- Vergessen, das ausgewählte Flugzeug zu prüfen.
- Ein OFP erstellen, bevor das Flugzeug gewechselt wurde.
- Bei VATSIM, IVAO oder PilotEdge einreichen, ohne den vorbefüllten Flugplan zu prüfen.
- Die Treibstoff- und Routeninformationen des OFP ignorieren.
- Vergessen, den Notizblock für ATC-Änderungen zu nutzen.
- Abbrechen, obwohl du beenden wolltest.
- Beenden, obwohl der Flug nicht wirklich abgeschlossen wurde.
- Den Simulator schließen, bevor du den Flug in FlyHub schließt.
- Offline-Check-ins auslassen, wenn du den Offline-Modus nutzt.

## Verwandte Seiten

<CardGroup cols={2}>
  <Card title="Meine Flüge" icon="list-checks" href="/de/my-flights">
    Deine Buchungsliste und Flug starten.
  </Card>
  <Card title="Bewertung und XP" icon="star" href="/de/scoring-xp">
    Wie dein abgeschlossener Flug bewertet wird.
  </Card>
  <Card title="Wiederherstellungs-Assistent" icon="rotate-ccw" href="/de/recovery-wizard">
    Die vollständige Wiederherstellung nach einem Absturz.
  </Card>
  <Card title="SimBrief-OFP erstellen" icon="file-text" href="/de/simbrief-ofp-generation">
    Erstelle und aktualisiere dein OFP.
  </Card>
</CardGroup>
