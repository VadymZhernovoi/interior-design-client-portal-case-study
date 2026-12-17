# Kundenportal für Interior-Design-Projekte

**Deutsch** · [English](README.en.md)

**Produktiv im Einsatz · Zugang auf Einladung**

https://github.com/user-attachments/assets/3ceb9bc7-0a75-46b9-9102-c3c93dd77354

*Einblick ins Kundenportal · 44 Sekunden*

Die Visualisierung und die Zeichnungen im Trailer stammen aus einem realen Projekt. Für die Demo wurden der Projektname sowie die Namen der Kundin und des Elektrikers geändert.

Das Portal für die Interior-Designerin Alena Zhernovaya bündelt Pläne, Fotos, Videos und Materiallisten nach Projektphase. Die Administration stellt ausgewählte Unterlagen bereit. Kundinnen und Kunden können Dateien im Browser ansehen, eine Stelle im Plan direkt markieren und den Stand der Abstimmung nachvollziehen. Die Projektverwaltung steht im Browser und in einer macOS-App zur Verfügung.

Die Administration lädt Projektbeteiligte per E-Mail ein und legt die Rechte für jede Person und jedes Projekt einzeln fest. So kann eine Kundin die gewünschte Position einer Steckdose im Plan markieren und dem überarbeiteten Entwurf zustimmen. Der Elektriker erhält nur den endgültig freigegebenen Plan zum Download für die Baustelle. Auch abgestimmte Zeichnungen und Materiallisten lassen sich gezielt mit Fachplanern und ausführenden Betrieben teilen.

## Architektur und Stack

| Bereich | Umsetzung |
| --- | --- |
| Oberfläche | HTML, CSS und JavaScript. Responsive Dateigalerie, PDF- und Bildvorschau, Planmarkierungen und rollenabhängige Aktionen. |
| macOS | App-Startpaket mit lokalem Python-Hilfsdienst und browserbasierter Oberfläche. |
| Backend | Node.js 20 mit HTTP-API. Der Server prüft bei jedem geschützten Zugriff die Sitzung und die Berechtigung für die angeforderte Aktion. |
| Konten und Anmeldung | Einmalige Einladungslinks per E-Mail. Für im Portal gesetzte Passwörter nutzt Node.js `scrypt` mit einem zufälligen Salt pro Passwort und einen zeitkonstanten Hashvergleich. Das Portal begrenzt Anmeldeversuche und Anfragen zum Zurücksetzen des Passworts. |
| Sitzungen im Browser | Signierte JSON Web Tokens (JWT) mit Ablaufzeit. Bei HTTPS setzt das Portal ein Cookie mit `Secure`, `HttpOnly` und `SameSite=Lax`. Bei Änderungen über den Browser prüft der Server zusätzlich die Herkunft der Anfrage zum Schutz vor CSRF. |
| Autorisierung | Getrennte Konten für Administration und Projektbeteiligte. Die API verknüpft die Funktion einer Person im Projekt mit den Zugriffsrechten für das Projekt, einzelne Dateien und Materialordner. |
| Persistenz | PostgreSQL 16 für Projektdaten, Zugriffsrechte, Kommentare und Freigabestatus. Uploads und Vorschaudateien liegen in einem separaten, persistenten Dateispeicher. |
| Dokumente | PDF.js im Browser. Poppler und ImageMagick für serverseitig erzeugte Vorschauen. |
| E-Mail | Microsoft 365 über Microsoft Graph und OAuth 2.0 für Einladungen, Rücksetzungen und Benachrichtigungen. |
| Hosting und Auslieferung | Ubuntu bei Hetzner, Docker Compose und Caddy für HTTPS. GitHub Actions für CI und Bereitstellung. |
| Qualitätssicherung | Node.js Test Runner für automatisierte Funktions- und API-Tests. Playwright prüft ausgewählte Anmelde-, Freigabe- und Galerieabläufe im Browser. |
| Datensicherung | Sicherungsaufträge per Zeitplan oder Schaltfläche in der Administration. Ein cron-Job erstellt Sicherungen mit `pg_dump` und `tar`. Geprüfte Kopien werden mit `age` verschlüsselt und per `rsync` über SSH auf einen zweiten Server übertragen. |
| Verfügbarkeitsmonitoring | Externe HTTPS- und Datenbankchecks per systemd-Timer mit automatischen Telegram-Meldungen bei Ausfall und Wiederherstellung des Portals. Der Portalserver prüft die Studio-Website per cron und meldet deren Statuswechsel über Microsoft 365 und Telegram. |
| Entwicklungswerkzeuge | Ich habe OpenAI Codex als KI-Assistenten für die Entwicklung und Bereitstellung eingesetzt. |

## Anmeldung und Zugriff

### Einladung, Anmeldung und Kontowiederherstellung

1. **Einladung.** Die Administration ordnet einer Person ein Projekt zu und sendet einen einmal verwendbaren Link an die hinterlegte E-Mail-Adresse. Der Link ist sieben Tage gültig. Die Aktivierung bestätigt, dass die Person Zugriff auf den Link hat. Ihre Identität prüft das Portal dabei nicht unabhängig.
2. **Aktivierung.** Beim Speichern des selbst gewählten Passworts prüft der Server erneut, ob die Einladung gültig und unbenutzt ist, das Konto aktiv ist und noch mindestens eine Projektberechtigung besteht. Mit der Aktivierung entwertet er den Link und startet die erste Sitzung.
3. **Weitere Anmeldungen.** Eingeladene Personen melden sich mit E-Mail-Adresse und Passwort an. Der Server prüft die Signatur und Ablaufzeit der Sitzung sowie den aktuellen Kontostatus. Nach einer Passwortänderung weist er ältere Sitzungen beim nächsten geschützten Zugriff zurück.
4. **Passwort vergessen.** Die Antwort auf die Anfrage lässt offen, ob ein Konto existiert. Für berechtigte Konten versendet das Portal einen signierten Link, der 30 Minuten gültig ist. Nach dem Zurücksetzen verfallen ältere Links und die Person meldet sich mit dem neuen Passwort an.

### Wer darf welche Entscheidung treffen?

| Beteiligte | Rechte im jeweiligen Projekt |
| --- | --- |
| Administration | Vergibt und entzieht Zugriffsrechte, wählt einzelne Unterlagen oder das gesamte Projekt aus und erteilt die endgültige Freigabe. |
| Kundinnen und Kunden | Können zugängliche Pläne kommentieren und markieren, einzelnen Dateien oder Positionen einer Materialliste zustimmen und ihre Zustimmung bis zur endgültigen Freigabe zurückziehen. |
| Fachplaner und ausführende Betriebe | Können zu den für sie freigegebenen Plänen Rückfragen direkt in der Zeichnung stellen. Auch mit Downloadrecht können sie keine Zustimmung im Namen der Kundschaft erteilen. |

Für einzelne Dateien gibt es die Stufen **Ansehen** und **Ansehen mit Druck und Download**. Die API prüft die aktuellen Rechte auch beim direkten Aufruf einer Datei oder Vorschau über einen Link aus einer E-Mail.

Entzieht die Administration den Zugriff auf ein Projekt, bleiben andere Projektberechtigungen erhalten. Sperrt sie das Konto oder entzieht die letzte Projektberechtigung, weist der Server auch eine bestehende Sitzung beim nächsten geschützten Zugriff zurück.

### Sicherheit und Grenzen

**Dokumentenzugriff.** Die gezielte Vergabe von Rechten und die Prüfung jeder Datei durch die API unterstützen das [Prinzip der geringsten Rechte nach OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html). Automatisierte HTTP-Tests prüfen, dass gespeicherte Links nach einem Widerruf keinen Zugriff mehr gewähren. Bereits gespeicherte Kopien bleiben außerhalb der Kontrolle des Portals. Auch im Ansichtsmodus sind Bildschirmaufnahmen möglich.

**Kontoschutz.** Bei der Anmeldung dient allein das Passwort als Faktor. Die Aktivierung per E-Mail zählt dafür nicht als zweiter Faktor. Damit erreicht die Anmeldung das in [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html) beschriebene Sicherheitsniveau AAL2 nicht.

**Nächste Schritte.** Für die Administration hat eine phishingresistente Mehrfaktor-Authentifizierung Priorität, etwa per Passkey mit verpflichtender PIN oder Biometrie am Gerät. Weitere Maßnahmen wären ein Abgleich neuer Passwörter mit einer Sperrliste kompromittierter Passwörter und eine Anpassung der [scrypt-Parameter an die OWASP-Empfehlungen](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#scrypt).

*Grundlage dieser Einschätzung sind der Anwendungscode und automatisierte Tests. Ein unabhängiges Sicherheitsaudit war nicht Teil der Prüfung.*

## Betrieb und Wiederherstellung

### Sicherungen nach Zeitplan und auf Abruf

In **Einstellungen → Serversicherungen** kann die Administration automatische Sicherungen aktivieren. Der Zeitplan unterstützt tägliche, wöchentliche und monatliche Läufe sowie Intervalle von mehreren Monaten. Die Startzeit bezieht sich auf die Berliner Zeitzone. **Jetzt sichern** fordert eine zusätzliche Sicherung über denselben Dienst an. Die Oberfläche zeigt den Fortschritt und den Zeitpunkt der letzten erfolgreichen Sicherung.

Der serverseitige Auftrag erstellt einen PostgreSQL-Dump mit `pg_dump` und komprimierte `tar`-Archive für die Projektdateien, den laufenden Anwendungsstand und die zur Wiederherstellung benötigte Serverkonfiguration. Ein SHA-256-Manifest dient zur Integritätsprüfung des vollständigen Sicherungssatzes. Ein separater Auftrag verschlüsselt die geprüfte Kopie mit `age` und überträgt sie mit `rsync` über SSH auf einen zweiten Server, der die Prüfsumme des Archivs kontrolliert.

Die Wiederherstellung führt Datenbank und Dateien aus demselben geprüften Sicherungssatz zusammen. Eine separate Anleitung beschreibt den Neuaufbau auf einem Ersatzserver. Anmeldung, Projektzugriff und Dateivorschau lassen sich vor dem produktiven Einsatz in einer isolierten Umgebung prüfen.

### Überwachung und Benachrichtigungen

Ein systemd-Timer auf einem zweiten Server prüft das Portal zweimal täglich per HTTPS. Der Healthcheck umfasst auch den Datenbankzugriff. Bei einer fehlgeschlagenen Probe wird der Abruf wiederholt. Ein bestätigter Ausfall und die Rückkehr zum Normalbetrieb lösen automatisch Telegram-Meldungen aus. Ergänzende Betriebschecks erfassen Containerstatus, Plattenbelegung und Größe der Sicherungen.

Umgekehrt prüft der Portalserver die Verfügbarkeit und Integrität der Studio-Website zweimal täglich zu einstellbaren Zeiten. Bei einer Störung oder Wiederherstellung der Website verschickt dieser Check automatisch sowohl eine E-Mail über Microsoft 365 als auch eine Telegram-Nachricht.

### Releases

GitHub Actions führt automatisierte Tests aus und stellt Änderungen in einer privaten Staging-Umgebung bereit. Der Produktionsworkflow wird manuell gestartet. Er fordert eine neue geprüfte Sicherung an und prüft anschließend die Erreichbarkeit der bereitgestellten Version.

## Einblick ins Portal

Die Abbildungen zeigen die deutsche Oberfläche mit eigens erstellten Demoprojekten, Konten, Adressen und Unterlagen. Ein Klick öffnet den Screenshot in voller Größe.

| Administration | Kundenansicht |
| --- | --- |
| [![Projektübersicht mit Phasen und Dateigalerie in der Administration](screenshots/de/admin.png)](screenshots/de/admin.png) | [![Freigegebene Projektunterlagen in der Kundenansicht](screenshots/de/client.png)](screenshots/de/client.png) |

### Aktionen direkt in der Galerie

In der Desktop-Mosaikansicht öffnet die Administration das Auswahlmenü per Rechtsklick. Die kompakte Kundengalerie zeigt ein Dateimenü mit den Aktionen, die für die jeweilige Datei freigegeben sind.

| Kontextmenü der Administration | Kontextmenü in der Kundenansicht |
| --- | --- |
| [![Kontextmenü einer Datei mit verfügbaren Verwaltungsaktionen](screenshots/de/admin-context-menu.png)](screenshots/de/admin-context-menu.png) | [![Kontextmenü einer freigegebenen Datei mit den verfügbaren Kundenaktionen](screenshots/de/client-context-menu.png)](screenshots/de/client-context-menu.png) |

### Teilen und Rückfragen klären

| Mehrere Dateien auswählen | Empfänger auswählen |
| --- | --- |
| [![Dateiauswahl in der Galerie für eine gemeinsame Freigabe](screenshots/de/select-files.png)](screenshots/de/select-files.png) | [![Auswahl von Demoempfängern für eine Freigabe](screenshots/de/recipients.png)](screenshots/de/recipients.png) |
| **Rechte pro Datei** | **E-Mail-Entwurf prüfen** |
| [![Einstellungen zum Ansehen, Drucken und Herunterladen einzelner Dateien](screenshots/de/permissions.png)](screenshots/de/permissions.png) | [![E-Mail-Entwurf mit Empfängern und Links zu den Unterlagen](screenshots/de/email-draft.png)](screenshots/de/email-draft.png) |
| **Kommentar am Grundriss** | |
| [![Markierung im Mustergrundriss und zugehöriger Demokommentar](screenshots/de/drawing-comment.png)](screenshots/de/drawing-comment.png) | |

### Entscheidungen nachvollziehen

Filter für abgestimmte und endgültig freigegebene Dateien zeigen den jeweiligen Stand mit Datum und Uhrzeit.

| Abgestimmt | Endgültig freigegeben |
| --- | --- |
| [![Nach abgestimmten Dateien gefilterte Galerie](screenshots/de/agreed.png)](screenshots/de/agreed.png) | [![Nach endgültig freigegebenen Dateien gefilterte Galerie](screenshots/de/approved.png)](screenshots/de/approved.png) |
