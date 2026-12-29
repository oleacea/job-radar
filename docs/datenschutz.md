# Job-Radar – Datenschutz-Notiz

Bewerbungs-Workflow mit n8n und Claude API (Human-in-the-Loop)
Stand: 29.12.2026, Status: in Betrieb (Version 1.3)

## 1. Zweck

Der Workflow unterstützt meine eigene Stellensuche. Er liest Job-Alerts, lässt passende Stellen durch eine KI vorsortieren und schlägt mir Bewerbungen vor. Nach meiner Freigabe entsteht ein Bewerbungs-Entwurf; versendet wird nichts automatisch, sondern nur von mir selbst.

Die Verarbeitung ist privat und betrifft meine eigene Bewerbung (Art. 2 Abs. 2 lit. c DSGVO). Trotzdem setze ich die Grundsätze der DSGVO bewusst um, so wie es in einem Unternehmen nötig wäre.

## 2. Datenfluss

| Schritt | Was passiert | Welche Daten |
|---|---|---|
| 1. Zeitplan | Start täglich um 8 und 17 Uhr | – |
| 2. Gmail | Liest ungelesene Mails mit dem Label „Jobalerts“ (StepStone, Indeed) | Job-Alert-Mails |
| 3. Bereinigung | Code-Baustein in n8n, vor jedem KI-Aufruf | Siehe Abschnitt 3 |
| 4. Claude Haiku | Liest die Stellen aus, mit fest vorgegebenem Antwortformat (JSON-Schema) | Nur bereinigter Anzeigentext |
| 5. Stellen aufbereiten | Setzt die echten Links in n8n wieder ein, sortiert doppelte Stellen aus | Bleibt in n8n; gemerkt werden nur Firma und Stellentitel (höchstens 1.000 Einträge) |
| 6. Claude Sonnet | Bewertet die Passung in Prozent mit kurzer Begründung; nur Stellen ab 70 % gehen weiter | Stelle und fachliches Profil ohne Namen und ohne Arbeitgebernamen |
| 7. Auswahl | Höchstens 3 Stellen pro Durchlauf, die besten zuerst | Bleibt in n8n |
| 8. Telegram | Schickt mir jede Stelle mit Buttons: Entwurf anlegen / überspringen; ohne Antwort verfällt die Anfrage nach 8 Stunden | Stelle, Link zur Anzeige, Bewertung und Ansprache (du/Sie); kein Lebenslauf |
| 9. Gmail-Entwurf | Nur nach meinem Klick: legt einen Entwurf mit Lebenslauf im Postfach an. Empfänger trage ich selbst aus der Anzeige ein, versendet wird nichts automatisch | Kurze Bewerbungs-Mail aus fester Vorlage, in du- oder Sie-Form passend zur Anzeige, und Lebenslauf |
| 10. Als gelesen markieren | Verarbeitete Job-Alerts werden in Gmail als gelesen markiert | – |
| Später: Arbeitnow | Offizielle REST-API als zweite Quelle, Vorfilter nach Stichworten | Öffentliche Stellenanzeigen |

## 3. Datenminimierung vor dem KI-Aufruf

Der Bereinigungs-Baustein läuft in n8n, bevor irgendetwas an Claude geht:

- **Nur nötige Felder:** Absender, Empfänger, Mail-Header und Rohdaten werden verworfen. Weiter gehen nur der Betreff und der Text.
- **Eigene Daten entfernt:** Anrede-Zeilen und mein Name werden gelöscht.
- **Daten Dritter entfernt:** Mailadressen und Telefonnummern, zum Beispiel von Ansprechpersonen, werden gelöscht.
- **Tracking-Links ersetzt:** Links in Job-Alerts enthalten Kennungen meines Kontos. Sie werden durch Platzhalter wie `[L1]` ersetzt und bleiben nur in n8n.
- **Fußbereich abgeschnitten:** Abmeldelinks und Kontohinweise werden entfernt.
- **Zweite Sicherung:** Claude gibt über ein festes Antwortformat nur Titel, Firma, Ort, Remote, Art der Stelle, Aufgaben, Anforderungen und Link-Nummer zurück und hat die Anweisung, keine Personen oder Kontaktdaten zu nennen. Was ein Filter übersieht, zum Beispiel einen Namen im Fließtext, wird so nicht weiterverarbeitet. Getestet am 21.12.2026 mit echten Job-Alerts: keine Personen oder Kontaktdaten im Ergebnis.
- **Lebenslauf:** Er geht nie an Claude oder Telegram, sondern liegt nur in Google Drive und wird erst nach meiner Freigabe an den Gmail-Entwurf angehängt.
- **Mein Name:** Er steht nur im festen Text der Bewerbungs-Mail in n8n, nie in einer Anfrage an Claude.

## 4. Eingesetzte Dienste

| Dienst | Rolle | Hinweise |
|---|---|---|
| n8n Cloud | Ausführung des Workflows | Speicherort EU (laut n8n Frankfurt, Microsoft Azure); Auftragsverarbeitungsvertrag mit EU-Standardvertragsklauseln verfügbar. Erfolgreiche und manuelle Ausführungen werden nicht gespeichert, nur fehlgeschlagene (zur Fehleranalyse) |
| Google Gmail / Drive | Postfach für die Jobsuche, Ablage des Lebenslaufs | Separates Konto nur für die Jobsuche; Lebenslauf nicht freigegeben |
| Anthropic Claude API | Auslesen, Bewertung | Kein Training mit API-Daten; Löschung nach spätestens 30 Tagen; Auftragsverarbeitungsvertrag ist Teil der Geschäftsbedingungen (Vertragspartner Anthropic Ireland); Übermittlung in die USA über EU-Standardvertragsklauseln |
| Telegram Bot API | Freigabe per Klick | Nur meine Chat-ID wird beliefert |
| Arbeitnow API (geplant) | Zusätzliche Stellenquelle | Laut Nutzungsbedingungen nur für persönliche, nicht kommerzielle Nutzung; keine Weitergabe |

## 5. Technische und organisatorische Maßnahmen

- **Zugangsdaten:** API-Schlüssel, Bot-Token und Passwörter liegen nur im Passwort-Manager und in den verschlüsselten Credentials von n8n. Nie in Dateien, Chats oder Screenshots.
- **Konten:** 2-Faktor-Authentifizierung für n8n.
- **Least Privilege:** Jede Zugangsberechtigung ist auf die nötige Domain beschränkt (googleapis.com, api.telegram.org, api.anthropic.com).
- **Versionierung:** Jede Änderung am Workflow bekommt eine neue Versionsnummer, aktuell Version 1.3.
- **Ausfallsicherheit:** Aufrufe an Gmail, Drive und Claude werden bei einem Fehler automatisch bis zu dreimal wiederholt. Fehlgeschlagene Läufe werden zur Analyse gespeichert.
- **Begrenzte Laufzeit:** Der Claude-API-Schlüssel läuft nach 90 Tagen ab. Das Guthaben ist auf 5 $ begrenzt, ohne automatisches Aufladen.
- **Mensch entscheidet:** Ohne meinen Klick entsteht nicht einmal ein Entwurf, und versendet wird nur von mir selbst. Pro Durchlauf kommen höchstens 3 Vorschläge.
- **Festes Antwortformat:** Beide Claude-Aufrufe nutzen ein JSON-Schema. Es gibt kein Feld für Personen oder Kontaktdaten.
- **Nur offizielle Quellen:** Job-Alerts und offizielle APIs, kein Scraping von Jobportalen.

## 6. Offene Punkte

- Fehler-Workflow mit Benachrichtigung per Telegram (später)

Quellen zu n8n: n8n-Preisseite (Speicherort Frankfurt), community.n8n.io (Beiträge zum Serverstandort), abgerufen am 21.12.2026.
Quellen zu Anthropic: anthropic.com/legal/commercial-terms, anthropic.com/legal/data-processing-addendum, privacy.claude.com (Artikel zu Training, Speicherdauer, Serverstandorten), abgerufen am 21.12.2026.
