# Kundenportal für Interior-Design-Projekte

**Deutsch** · [English](README.en.md)

**Produktiv im Einsatz · Zugang auf Einladung**

https://github.com/user-attachments/assets/3ceb9bc7-0a75-46b9-9102-c3c93dd77354

*Einblick ins Kundenportal · 44 Sekunden*

Die Visualisierung und die Zeichnungen im Trailer stammen aus einem realen Projekt. Für die Demo wurden der Projektname sowie die Namen der Kundin und des Elektrikers geändert.

Das Portal für die Interior-Designerin Alena Zhernovaya bündelt Pläne, Fotos, Videos und Materiallisten nach Projektphase. Die Administration stellt ausgewählte Unterlagen bereit. Kundinnen und Kunden können Dateien im Browser ansehen, eine Stelle im Plan direkt markieren und den Stand der Abstimmung nachvollziehen. Die Projektverwaltung steht im Browser und in einer macOS-App zur Verfügung.

Die Administration kann abgestimmte oder endgültig freigegebene Zeichnungen und Materialunterlagen auch mit Fachplanern und ausführenden Betrieben teilen. Mit Downloadberechtigung können diese die Dateien lokal speichern und bei der Umsetzung des Projekts als Arbeitsgrundlage nutzen.

## Architektur und Stack

| Bereich | Umsetzung |
| --- | --- |
| Oberfläche | HTML, CSS und JavaScript. Responsive Dateigalerie, PDF- und Bildvorschau, Planmarkierungen und rollenabhängige Aktionen. |
| macOS | App-Startpaket mit lokalem Python-Hilfsdienst und browserbasierter Oberfläche. |
| Backend | Node.js 20 mit HTTP-API. Serverseitige Prüfung von Sitzung, Projektzugriff und Berechtigung pro Datei. |
| Persistenz | PostgreSQL 16 für Projektdaten, Zugriffsrechte, Kommentare und Freigabestatus. Uploads und Vorschaudateien liegen in einem separaten, persistenten Dateispeicher. |
| Dokumente | PDF.js im Browser. Poppler und ImageMagick für serverseitig erzeugte Vorschauen. |
| E-Mail | Microsoft 365 über Microsoft Graph und OAuth 2.0 für Einladungen, Rücksetzungen und Benachrichtigungen. |
| Hosting und Auslieferung | Ubuntu bei Hetzner, Docker Compose und Caddy für HTTPS. GitHub Actions für CI und Bereitstellung. |
| Qualitätssicherung | Node.js Test Runner für automatisierte Funktions- und API-Tests. Playwright prüft ausgewählte Anmelde-, Freigabe- und Galerieabläufe im Browser. |
| Datensicherung | Sicherungsaufträge per Zeitplan oder Schaltfläche in der Administration. Ein cron-Job erstellt Sicherungen mit `pg_dump` und `tar`. Geprüfte Kopien werden mit `age` verschlüsselt und per `rsync` über SSH auf einen zweiten Server übertragen. |
| Verfügbarkeitsmonitoring | Externe HTTPS- und Datenbankchecks per systemd-Timer mit automatischen Telegram-Meldungen bei Ausfall und Wiederherstellung des Portals. Der Portalserver prüft die Studio-Website per cron und meldet deren Statuswechsel über Microsoft 365 und Telegram. |
| Entwicklungswerkzeuge | Ich habe OpenAI Codex als KI-Assistenten für die Entwicklung und Bereitstellung eingesetzt. |

## Anmeldung und Zugriff

- Die Administration vergibt Zugriff und lädt Kundinnen und Kunden per E-Mail ein. Über einen zeitlich begrenzten Einmal-Link legen sie ihr eigenes Passwort fest.
- Passwörter werden mit scrypt und individuellem Salt gehasht. Nach der Anmeldung nutzt der Browser ein signiertes Sitzungstoken in einem geschützten HttpOnly-Cookie. Anmeldeversuche sind begrenzt. Die Wiederherstellung erfolgt über einen zeitlich begrenzten Link an die hinterlegte Adresse.
- Die API prüft die aktuellen Rechte auch beim direkten Aufruf einer Datei oder Vorschau. Die Administration kann einzelne Dateien zum Ansehen, Drucken oder Herunterladen freigeben. Ein Widerruf greift auch bei bereits gespeicherten Links.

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
