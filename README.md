# Job-Radar

**Bewerbungs-Workflow mit n8n und Claude: Eine KI sortiert Job-Alerts vor, die Entscheidung bleibt beim Menschen (Human in the Loop).**

![Workflow in n8n](screenshots/workflow.png)

*Echter Durchlauf in n8n: 8 Job-Alerts gelesen, 37 Stellen ausgelesen und bewertet, 1 Stelle ab 70 % zur Freigabe per Telegram.*

## Auf einen Blick

- Liest täglich Job-Alerts und lässt Claude jede Stelle auslesen und mit dem Profil abgleichen
- Persönliche Daten werden **vor** jedem KI-Aufruf entfernt (Datenminimierung)
- Ohne Klick in Telegram wird nichts angelegt und nichts versendet

## Idee

In meiner Bewerbungsphase erhalte ich täglich Job-Alerts von StepStone und Indeed. Viele Vorschläge passen nicht zu meinem Profil, trotzdem musste jede Mail geöffnet und manuell vorsortiert werden. Das hat täglich Zeit gekostet.

Diese Vorarbeit übernimmt jetzt eine KI, nach klaren Regeln: Die Entscheidung über jede Bewerbung bleibt bei mir, und persönliche Daten gehen nicht an die KI. Gleichzeitig ist das Projekt ein praktischer Test, wie sich KI verantwortungsvoll in einen echten Arbeitsablauf einbinden lässt. Vor genau dieser Frage stehen derzeit viele Unternehmen.

## Ablauf

```mermaid
flowchart LR
    A[Schedule Trigger<br>8 und 17 Uhr] --> B[Gmail<br>Job-Alerts lesen]
    B --> C[Code-Node<br>Datenminimierung]
    C --> D[Claude Haiku<br>Stellen auslesen]
    D --> E[Claude Sonnet<br>Passung bewerten]
    E --> F[Telegram<br>Freigabe per Klick]
    F --> G[Gmail-Entwurf<br>Vorlage + Lebenslauf]
    classDef normal fill:#f3f4f6,stroke:#9ca3af,color:#1f2937
    classDef ki fill:#cfe3d4,stroke:#5f7f66,color:#1f2937
    classDef mensch fill:#5f7f66,stroke:#5f7f66,color:#ffffff
    class A,B,C,G normal
    class D,E ki
    class F mensch
```

Hellgrün: KI-Schritt, Dunkelgrün: menschliche Entscheidung (Human in the Loop)

1. **Schedule Trigger:** startet den Workflow täglich um 8 und 17 Uhr.
2. **Gmail:** liest ungelesene Job-Alerts aus einem separaten Postfach für die Jobsuche.
3. **Code-Node:** entfernt Namen, Anreden, Kontaktdaten und Fußbereiche. Links werden durch Platzhalter ersetzt und bleiben in n8n.
4. **Claude Haiku:** extrahiert die Stellen strukturiert: Titel, Firma, Ort, Remote, Aufgaben, Anforderungen. Außerdem erkennt Haiku, ob die Anzeige duzt oder siezt.
5. **Code-Node:** setzt die Links wieder ein und filtert bereits bewertete Stellen heraus.
6. **Claude Sonnet:** bewertet die Passung zum Profil in Prozent mit Begründung. Nur Stellen ab 70 % gehen weiter, pro Lauf höchstens drei.
7. **Telegram:** zeigt jede Stelle mit Passung, Begründung und Ansprache (du/Sie). Der Workflow wartet auf meine Entscheidung: „Entwurf anlegen“ oder „Überspringen“. Ohne Antwort verfällt die Anfrage nach 8 Stunden.
8. **Gmail:** legt nach Freigabe einen Entwurf aus einer festen Textvorlage an, in du- oder Sie-Form passend zur Anzeige, mit Lebenslauf im Anhang. Der Versand erfolgt manuell.

## Komponenten

| Komponente | Einsatz | Begründung |
|---|---|---|
| n8n Cloud | Orchestrierung | Jeder Schritt als Node sichtbar und nachvollziehbar, Hosting in der EU |
| Claude Haiku 5.5 | Extraktion | Klar umrissene Aufgabe, schnelles und günstiges Modell reicht |
| Claude Sonnet 5.5 | Bewertung | Urteilsvermögen beim Abgleich mit dem Profil erforderlich |
| HTTP Request | Claude API | Direkter API-Aufruf mit festem Antwortformat per JSON-Schema |
| Telegram Bot | Freigabe | Entscheidung per Klick am Handy, keine eigene App nötig |
| Gmail, Drive | Postfach, Lebenslauf | Separates Konto nur für die Jobsuche, Lebenslauf nicht freigegeben |

Bewusst ausgeschlossen: kein automatisches Auslesen von Jobportalen, nur offizielle Job-Alerts, und kein automatischer Versand von Bewerbungen.

## Datenschutz

- **Datenminimierung:** Die KI erhält nur den bereinigten Text der Stellenanzeigen, keine Daten über mich und keine Kontaktdaten von Ansprechpersonen.
- **Festes Antwortformat:** Das JSON-Schema enthält kein Feld für Personen.
- **Lebenslauf:** wird nie an die KI oder an Telegram übertragen.
- **Zugänge:** Schlüssel nur im Passwort-Manager und verschlüsselt als Credentials in n8n. Jeder Zugang ist auf die benötigte Domain beschränkt.
- **Speicherdauer:** Erfolgreiche Durchläufe werden nicht gespeichert, nur Fehler zur Analyse.
- **Anbieter:** Kein Training mit API-Daten, Löschung nach 30 Tagen. Auftragsverarbeitungsverträge mit n8n und Anthropic.

Datenflüsse, Speicherdauer und Schutzmaßnahmen sind zusätzlich in einer [Datenschutz-Notiz](docs/datenschutz.md) dokumentiert.

## Einrichtung

1. In n8n über **Import from File** die Dateien aus [`workflow/`](workflow/) laden.
2. Eigene Credentials für Gmail, Google Drive, Anthropic und Telegram anlegen. Die Dateien enthalten keine Zugangsdaten.
3. Platzhalter ersetzen: `DEIN_LABEL` (Gmail-Label der Job-Alerts), `DEINE_CHAT_ID` (Telegram-Chat-ID), die Lebenslauf-Datei im Node *Lebenslauf laden*, `DEIN NAME` im Mailtext sowie Profil und Bewertungskriterien im Claude-Prompt.

## Test und Erkenntnisse

- Getestet mit echten Job-Alerts: Fachfremde Stellen wurden mit 8 bis 15 % nachvollziehbar aussortiert, eine passende Stelle lief bis zum fertigen Entwurf mit Lebenslauf durch.
- Im Fußbereich der Mails standen Links mit Kennungen meines Kontos. Die Bereinigung schneidet diesen Bereich jetzt vor dem KI-Aufruf ab.
- Version 1.2: Das Anschreiben kommt nicht mehr von der KI, sondern aus einer eigenen Vorlage. So bleibt der Text persönlich, und die KI liefert nur die Entscheidung du oder Sie.
- Sonderzeichen wie Gendersternchen in Stellentiteln brachen die Formatierung in Telegram. Sie werden jetzt vor dem Senden maskiert.
- Version 1.3: Im Betrieb brach ein Lauf mit einer Fehlermeldung ab. Seitdem wiederholen alle Aufrufe an Gmail, Drive und Claude einen Fehler automatisch bis zu dreimal. Eine einzelne fehlerhafte Mail stoppt nicht mehr den ganzen Lauf, und leere Mails werden abgefangen.
- Eine Automatisierung braucht eine Fehlerbehandlung: Externe Dienste sind nicht immer erreichbar.
- Ein Prompt allein reicht für Automatisierung nicht. Erst das feste Antwortformat macht die Ergebnisse zuverlässig weiterverarbeitbar.
- Die Modellwahl nach Aufgabe senkt die Kosten, ohne an Qualität zu verlieren.
- Datenschutz lässt sich mit wenig Aufwand umsetzen, wenn er von Anfang an Teil der Architektur ist.

## Ausblick

- [ ] Fehler-Workflow mit Benachrichtigung per Telegram
- [ ] Zweite Stellenquelle über eine offizielle Schnittstelle
