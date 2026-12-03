---
title: "Abhängigkeits-Scans in der CI-Pipeline mit Trivy und GitHub Actions"
date: 2026-12-01
description: "Build-Pipelines, CI vs. CD, die wichtigsten Arten von Sicherheitsscannern und ein schrittweiser Rollout von Trivy als GitHub Action über mehrere Repositories, inklusive JSON-Berichten und der Auswertung der Ergebnisse."
tags: ["Sicherheit", "ci-cd", "github actions", "trivy"]
---

## Die Ausgangslage

Eine Situation, die ich oft sehe: Die Hosting-Plattform veröffentlicht jeden Push automatisch, aber nichts prüft den Code, bevor er live geht. Das Deployment ist automatisiert, die Qualitätskontrolle nicht.

Bei einem aktuellen Rollout über fünf Repositories war das Ziel, die erste automatische Prüfung in diesen Weg einzubauen: **jeden Push mit Trivy auf bekannte Schwachstellen in Drittbibliotheken scannen, als GitHub Action, mit einem Bericht nach Schweregraden.** Diese Anleitung erklärt die Konzepte dahinter und den genauen Rollout, den ich verwendet habe.

## Was eine Build-Pipeline ist

Eine Build-Pipeline ist die Abfolge automatischer Schritte, die Code durchläuft zwischen „Ich habe meine Änderungen gespeichert“ und „Nutzer können es verwenden“. Man kann sie sich wie ein Fließband vorstellen: Jede Station erledigt eine Aufgabe, und das Produkt geht nur weiter, wenn es die Prüfung besteht.

1. **Code holen**: eine frische Kopie der neuesten Version.
2. **Installieren** der Abhängigkeiten.
3. **Bauen** (Build): den Quellcode in etwas Lauffähiges verwandeln.
4. **Testen**: die automatischen Prüfungen ausführen.
5. **Scannen**: nach Sicherheitsproblemen suchen. Hier gehört **Trivy** hin.
6. **Ausliefern** (Deploy): online stellen.

Automatisierung ist wichtig, weil Menschen Schritte vergessen und Dinge übersehen, besonders unter Zeitdruck. Eine Pipeline führt jedes Mal dieselben Prüfungen aus, bei jeder Änderung.

## CI vs. CD

**CI (Continuous Integration)**: Jeder Push wird automatisch geprüft (gebaut, getestet, gescannt), damit Probleme gefunden werden, solange die Änderung noch klein und frisch ist.

**CD (Continuous Delivery oder Deployment)**: Sobald die Prüfungen bestanden sind, wird der Code automatisch auf einen Server ausgeliefert, wo die Nutzer ihn erreichen.

Eine einfache Unterscheidung: CI beantwortet *„Ist dieser Code in Ordnung?“*, CD beantwortet *„Dann ab damit.“* Ein Projekt mit CD, aber ohne CI liefert alles aus, was gepusht wird, und genau diese Lücke schließt ein Scanner.

## Arten von Sicherheitsscannern, und wo Trivy hineinpasst

Zuerst zwei Begriffe. Eine **bekannte Schwachstelle** ist ein Sicherheitsfehler, der bereits gefunden und in einer öffentlichen Datenbank veröffentlicht wurde, mit einer ID wie `CVE-2026-12345`. Eine **Abhängigkeit** (Dependency) ist eine Bibliothek, die ein Projekt installiert, statt den Code selbst zu schreiben. Scanner vergleichen die Versionen der Abhängigkeiten mit diesen Datenbanken.

| Scanner-Typ | Was er prüft | Beispiel für einen Fund | Macht Trivy das? |
| --- | --- | --- | --- |
| SAST (statische Analyse) | Den eigenen Code, ohne ihn auszuführen | Eine Login-Funktion, die für SQL-Injection anfällig ist | Nein |
| SCA (Software Composition Analysis) | Die installierten Bibliotheken | Eine Bibliotheksversion mit einer bekannten Schwachstelle | **Ja, seine Hauptaufgabe** |
| Secret Scanning | Jede Datei im Repository | Ein Passwort oder API-Schlüssel, der versehentlich committet wurde | Ja, standardmäßig aktiv |
| Fehlkonfiguration (IaC) | Dockerfiles, Kubernetes- und andere Konfigurationsdateien | Ein Container, der als Admin-Benutzer läuft | Ja |
| Container-Image-Scanning | Ein gebautes Docker-Image | Veraltete Systempakete im Image | Ja |
| DAST (dynamische Analyse) | Die laufende App, von außen geprüft | Eine Seite, die bei einem Angriff Daten preisgibt | Nein |

Der entscheidende Punkt: **Trivy ist in erster Linie ein SCA-Werkzeug.** Ein sauberer Trivy-Bericht bedeutet, dass die Bibliotheken keine bekannten Probleme haben. Er bedeutet **nicht**, dass der eigene Code sicher ist; dafür braucht man ein SAST-Werkzeug.

## GitHub Actions in fünf Begriffen

GitHub Actions führt Pipelines aus, die in Dateien unter `.github/workflows/` definiert sind. Keine Datei in diesem Ordner, keine Pipeline.

- **Workflow**: die ganze Rezeptdatei.
- **Event**: was ihn startet (der Block `on:`). `push` läuft bei jedem Push, `workflow_dispatch` fügt einen Button „Run workflow“ hinzu, `schedule` läuft nach Zeitplan.
- **Runner**: eine frische, temporäre Maschine, die den Workflow ausführt (`runs-on:`). Sie wird nach dem Job gelöscht, samt allen Dateien.
- **Job**: eine Gruppe von Schritten, die zusammen auf einem Runner laufen.
- **Step**: eine Anweisung. `uses:` führt eine fertige Action aus, `run:` einen eigenen Befehl, und `with:` übergibt Einstellungen an eine Action.

## Der Workflow

```yaml
name: Trivy security scan

on:
  push:
  workflow_dispatch:

jobs:
  trivy:
    runs-on: ubuntu-latest
    steps:
      - name: Get the code
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Scan dependencies with Trivy
        uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25 # v0.36.0
        with:
          scan-type: fs
          scan-ref: .
          format: table

      - name: Scan again and save the report as JSON
        uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25 # v0.36.0
        with:
          scan-type: fs
          scan-ref: .
          format: json
          output: trivy-report.json

      - name: Save the JSON report on the run page
        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: trivy-report
          path: trivy-report.json
```

Worauf es ankommt:

- **„Get the code“ kommt zuerst.** Der Runner startet leer; ohne Checkout gibt es nichts zu scannen.
- `scan-type: fs` scannt die Dateien auf der Festplatte, und `scan-ref: .` beginnt im Wurzelverzeichnis des Repositorys.
- **Jede Action ist auf einen vollständigen Commit-SHA festgepinnt**, mit der Version als Kommentar. Ein Tag wie `v0.36.0` kann auf anderen Code umgebogen werden, ein Commit-SHA nicht. Bei einem Sicherheitswerkzeug in der Pipeline macht das einen Unterschied.
- Der **zweite Scan schreibt JSON**. Die Tabelle ist für Menschen, die das Log lesen; JSON ist für Werkzeuge und Dashboards.
- Weil der Runner nach dem Job gelöscht wird, **lädt der letzte Schritt das JSON als Artefakt hoch**, eine Datei, die auf der Seite des Laufs zum Download bereitliegt (standardmäßig 90 Tage).

## Der Rollout, Schritt für Schritt

1. Einen Branch für die Änderung erstellen, damit `main` unberührt bleibt.
2. Den Workflow als `.github/workflows/trivy.yml` anlegen.
3. Committen und pushen. Der Push selbst startet den ersten Scan, weil der Workflow auf `push` hört.
4. Den Tab **Actions** öffnen und den Bericht im Log des Laufs lesen.
5. Einen Pull Request mit den Ergebnissen in der Beschreibung öffnen: Summen pro Schweregrad, die kritischen Funde und die Versionen, die sie beheben.
6. Sobald das erste Repository funktioniert, dieselbe Datei **eines nach dem anderen** in die anderen ausrollen und jeden Lauf prüfen, bevor es weitergeht.

Drei Regeln, die ich bei jedem solchen Rollout befolge:

- **Ein grüner Haken bedeutet nicht „keine Schwachstellen“.** Standardmäßig berichtet Trivy, lässt den Lauf aber nicht fehlschlagen. Das Log lesen.
- **Nur die Dateien committen, die man ändern will.** Die Workflow-Datei mit ihrem genauen Pfad vormerken, damit fremde lokale Änderungen nie mitrutschen.
- **An einem Repository beweisen, dann ausrollen.** Beim ersten kommen die Überraschungen; der Rest sollte schnell und unspektakulär sein.

## Den Bericht lesen

Jede Zeile ist eine Schwachstelle in einer Bibliothek:

- **Library**: das betroffene Paket.
- **Vulnerability**: seine öffentliche ID (`CVE-…` oder `GHSA-…`).
- **Severity**: vom schlimmsten zum harmlosesten: CRITICAL, HIGH, MEDIUM, LOW, UNKNOWN.
- **Installed Version**: was man jetzt hat.
- **Fixed Version**: die Version, die das Problem behebt. Diese Spalte ist die To-do-Liste.

**Direkte vs. indirekte Abhängigkeiten.** Die Bibliotheken, die man auswählt, stehen in der `package.json`. Jede von ihnen bringt weitere mit, die wiederum weitere mitbringen, und alle werden installiert. Die vollständige Liste mit exakten Versionen steht in der `package-lock.json`, deshalb scannt Trivy die Lockfile. Steckt ein Fund in einer indirekten Bibliothek, besteht die Lösung oft darin, die direkte Bibliothek zu aktualisieren, die sie mitgebracht hat.

## Was die ersten Scans gezeigt haben

Drei der fünf Repositories hatten **kritische** Funde, vor allem im Web-Framework und in den Authentifizierungsbibliotheken der Frontend-Apps. Für jeden gab es bereits eine behobene Version. Sie zu beheben ist eine eigene, sorgfältige Arbeit (aktualisieren, dann überprüfen), die ich im [nächsten Artikel](../fixing-every-critical-vulnerability/) beschreibe.

## Was Trivy nicht sehen kann

Fehler im eigenen Code (dafür braucht man **SAST**) und Probleme, die erst bei laufender App auftreten (dafür braucht man **DAST**). Abhängigkeits-Scans sind eine Verteidigungsschicht, nicht die ganze Mauer.

## Der nächste Schritt: kritische Funde blockieren den Build

Sobald die vorhandenen kritischen Funde behoben sind, sollte der Scan nicht mehr nur informieren. Trivy kann den Job fehlschlagen lassen, wenn es findet, was man festlegt:

```yaml
with:
  scan-type: fs
  scan-ref: .
  severity: CRITICAL
  ignore-unfixed: true
  exit-code: "1"
```

Wenn eine Branch Protection diese Prüfung verlangt, kann ein Pull Request, der eine kritische Schwachstelle mit verfügbarer Korrektur einführt, nicht mehr gemerged werden.

## Das Wichtigste in Kürze

- Eine Build-Pipeline ist ein Fließband für Code: **CI** prüft ihn, **CD** liefert ihn aus.
- **Trivy ist hauptsächlich SCA**: Es prüft die Bibliotheken, dazu Secrets und Konfigurationsdateien, aber nicht den eigenen Code.
- Actions auf Commit-SHAs festpinnen und von jedem Bericht ein **JSON-Artefakt** aufbewahren.
- Ein grüner Haken bedeutet nur, dass der Scan gelaufen ist. **Den Bericht lesen** und die Spalte „Fixed Version“ als To-do-Liste nutzen.
- An einem Repository beweisen, dann ausrollen.
- Sobald der Rückstand abgearbeitet ist, **den Build bei CRITICAL fehlschlagen lassen**.
