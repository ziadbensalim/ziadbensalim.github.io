---
title: "Was ich heute gelernt habe: Einen Sicherheitsscanner in eine Build-Pipeline einbauen"
date: 2026-12-01
description: "Build-Pipelines, CI vs. CD, die verschiedenen Arten von Sicherheitsscannern und wie ich Trivy als GitHub Action in unsere Projekte eingebaut habe."
tags: ["Praktikum", "Sicherheit", "ci/cd", "github actions", "trivy"]
---

## Die Aufgabe

Heute habe ich in meinem Praktikum eine Aufgabe bekommen: **„Trivy in die Build-Pipeline einbauen.“** Trivy sollte als GitHub Action laufen. Bei jedem Push sollte es die Bibliotheken, die unsere Projekte benutzen, auf bekannte Sicherheitsprobleme prüfen und einen Bericht mit Schweregraden erstellen. Zuerst mit einem Projekt anfangen und es dann, wenn es funktioniert, auf die anderen ausrollen.

Bevor ich irgendetwas angefasst habe, musste ich vier Dinge verstehen:

- Was eine Build-Pipeline ist
- Was CI/CD bedeutet
- Welche Arten von Sicherheitsscannern es gibt (und wo **Trivy** hineinpasst)
- Was eine GitHub Action ist

Dieser Beitrag sind meine Notizen, so geschrieben, wie ich es mir am ersten Tag erklärt gewünscht hätte.

## Was ist eine Build-Pipeline?

Eine Build-Pipeline ist die Liste automatischer Schritte, die Code durchläuft zwischen „Ich habe meine Änderungen gespeichert“ und „Echte Nutzer können es benutzen“. Ich stelle mir ein Fließband in einer Fabrik vor: Jede Station erledigt eine Aufgabe, und das Produkt geht nur weiter, wenn es die Prüfung besteht.

Eine typische Pipeline sieht so aus:

1. **Code holen**: eine frische Kopie der neuesten Version.
2. **Installieren** der Bibliotheken, die er braucht.
3. **Bauen** (Build): den Code in etwas verwandeln, das laufen kann.
4. **Testen**: automatische Prüfungen ausführen.
5. **Scannen**: nach Sicherheitsproblemen suchen. Hier kommt **Trivy** ins Spiel.
6. **Ausliefern** (Deploy): online stellen.

Warum automatisieren? Weil Menschen Schritte vergessen und Dinge übersehen, besonders wenn sie müde sind oder es eilig haben. Eine Maschine führt jedes Mal dieselben Prüfungen aus, bei jeder Änderung.

## CI vs. CD

**CI (Continuous Integration)** bedeutet: Jedes Mal, wenn jemand Code pusht, wird er automatisch geprüft: gebaut, getestet, gescannt. Das Ziel ist, Probleme früh zu finden, solange die Änderung noch klein ist und man sie noch im Kopf hat.

**CD (Continuous Delivery oder Deployment)** bedeutet: Sobald die Prüfungen bestanden sind, wird der Code automatisch auf einen Server ausgeliefert, wo die Nutzer ihn erreichen.

Die einfachste Eselsbrücke, die ich gefunden habe: CI beantwortet „Ist dieser Code in Ordnung?“, und CD beantwortet „Gut, dann ab damit.“

In den Projekten, an denen ich gearbeitet habe, gab es CD schon: Die Hosting-Plattform hat die Apps automatisch ausgeliefert. Aber es gab kein CI, also hat nichts den Code geprüft, bevor er rausging. Meine Aufgabe war, die erste CI-Prüfung hinzuzufügen.

## Arten von Sicherheitsscannern, und wo Trivy hineinpasst

**Trivy** ist hauptsächlich ein **SCA**-Werkzeug: Es prüft die Bibliotheken, die ein Projekt benutzt, nicht den Code, den wir selbst schreiben. Das war das Wichtigste, was ich heute gelernt habe.

Zuerst zwei Begriffe, die ich lernen musste. Eine **bekannte Schwachstelle** ist ein Sicherheitsfehler, den jemand schon gefunden und in einer öffentlichen Liste veröffentlicht hat. Jede bekommt eine ID, zum Beispiel `CVE-2026-12345`. Eine **Abhängigkeit** (Dependency) ist eine Bibliothek, die ein Projekt installiert, statt den Code selbst zu schreiben. Scanner vergleichen die Versionen der Abhängigkeiten mit diesen öffentlichen Listen.

| Scanner-Typ | Was er prüft | Beispiel für einen Fund | Macht Trivy das? |
| --- | --- | --- | --- |
| SAST (statische Analyse) | Den Code, den wir schreiben, ohne ihn auszuführen | Eine Login-Funktion, die für SQL-Injection anfällig ist | Nein |
| SCA (Software Composition Analysis) | Die Bibliotheken, die wir installieren | Eine Bibliotheksversion mit einer bekannten Schwachstelle | **Ja, seine Hauptaufgabe** |
| Secret Scanning | Jede Datei im Repository | Ein Passwort oder API-Schlüssel, der aus Versehen committet wurde | Ja, standardmäßig aktiv |
| Fehlkonfiguration (IaC) | Konfigurationsdateien wie Dockerfiles oder Kubernetes-Dateien | Ein Container, der als Admin-Benutzer läuft | Ja |
| Container-Image-Scanning | Ein gebautes Docker-Image | Veraltete Systempakete im Image | Ja |
| DAST (dynamische Analyse) | Die laufende App, von außen angegriffen | Eine Seite, die Daten preisgibt, wenn man sie anstößt | Nein |

Ein sauberer Trivy-Bericht bedeutet also **nicht**, dass der Code sicher ist. Er bedeutet, dass die Bibliotheken, die wir benutzen, keine bekannten Probleme haben. Für unseren eigenen Code bräuchte man ein separates Werkzeug vom Typ **SAST**.

## Was ist eine GitHub Action?

GitHub Actions ist der eingebaute Weg von GitHub, eine Pipeline auszuführen. Man schreibt eine Rezeptdatei, legt sie in den Ordner `.github/workflows/`, und GitHub führt sie von selbst aus. Keine Datei in diesem Ordner bedeutet: Es läuft nichts.

Die Begriffe, die ich lernen musste:

- **Workflow**: die ganze Rezeptdatei.
- **Event**: was ihn startet (der Teil `on:`). Zum Beispiel läuft `push` bei jedem Push, `workflow_dispatch` fügt einen Button „Run workflow“ hinzu, und `schedule` läuft nach Zeitplan.
- **Runner**: ein frischer, temporärer Computer, den GitHub einem leiht, um das Rezept auszuführen (`runs-on:`). Er wird gelöscht, wenn der Job endet, samt allen Dateien.
- **Job**: eine Gruppe von Schritten, die zusammen auf einem Runner laufen.
- **Step**: eine einzelne Anweisung. `uses:` bedeutet eine fertige Action, die jemand anderes gebaut hat; `run:` bedeutet einen Befehl, den ich selbst schreibe. `with:` übergibt Einstellungen an eine fertige Action.

Das ist der Workflow, den ich geschrieben habe:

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

Der erste Schritt ist der wichtigste: Der Runner startet leer, ohne „Get the code“ gibt es also nichts zu scannen. `scan-type: fs` bedeutet, Dateien auf der Festplatte zu scannen, und `scan-ref: .` bedeutet, im aktuellen Ordner zu beginnen. Die langen Codes nach dem `@` heften jede Action an eine exakte Version, damit niemand unter demselben Namen anderen Code unterschieben kann.

## Was ich gemacht habe, Schritt für Schritt

Ich habe jeden Befehl selbst im Terminal von VS Code eingetippt. Die Schritte, in dieser Reihenfolge:

1. Einen neuen Branch für die Änderung erstellt, damit der Hauptcode unberührt bleibt.
2. Die Workflow-Datei unter `.github/workflows/trivy.yml` angelegt.
3. Sie committet und gepusht. Der Push selbst hat den ersten Scan gestartet, weil der Workflow auf `push` hört.
4. Den Tab **Actions** auf GitHub geöffnet und den Bericht im Log des Laufs gelesen.
5. Einen Pull Request geöffnet und die Ergebnisse in seine Beschreibung geschrieben: die Summen pro Schweregrad, die kritischen Funde und welche Versionen sie beheben.
6. Als das erste Projekt funktioniert hat, dieselbe Datei in die anderen Projekte kopiert, **eines nach dem anderen**, und jeden Lauf geprüft, bevor ich weitergemacht habe.
7. Einen JSON-Export hinzugefügt. Die Tabelle ist für Menschen, JSON ist für Werkzeuge. Weil der Runner nach dem Job gelöscht wird, lädt ein zweiter Schritt die Datei als **Artefakt** hoch: eine Datei, die 90 Tage lang auf der Seite des Laufs zum Download bereitliegt.

Drei praktische Lektionen:

- **Ein grüner Haken bedeutet nicht „keine Schwachstellen“.** Standardmäßig berichtet Trivy nur; es lässt den Lauf nicht fehlschlagen. Ich muss das Log öffnen und lesen.
- **Nur die Dateien committen, die man ändern wollte.** In einem Projekt gab es auf meinem Rechner eine fremde, nicht committete Änderung. Ich habe `git add` nur mit dem Pfad meiner Datei benutzt, also blieb diese Änderung draußen.
- **Klein anfangen, dann ausrollen.** Weil ich es zuerst an einem Projekt bewiesen hatte, gingen die anderen Projekte schnell und unspektakulär, und genau so soll es sein.

## Wie man den Trivy-Bericht liest

Jede Zeile in Trivys Tabelle ist ein Problem in einer Bibliothek. Die wichtigen Spalten:

- **Library**: welches Paket das Problem hat.
- **Vulnerability**: seine öffentliche ID, zum Beispiel `CVE-…` oder `GHSA-…`.
- **Severity**: wie schlimm es ist, vom schlimmsten zum harmlosesten: CRITICAL, HIGH, MEDIUM, LOW, UNKNOWN.
- **Installed Version**: was wir jetzt haben.
- **Fixed Version**: die Version, die das Problem behebt. Das ist die nützlichste Spalte, denn sie sagt genau, worauf man aktualisieren muss.

**Direkte vs. indirekte Bibliotheken.** Die Bibliotheken, die wir auswählen, stehen in der `package.json`. Aber jede von ihnen benutzt andere Bibliotheken, die wiederum andere benutzen, und so weiter. Alle werden installiert, und die vollständige Liste mit exakten Versionen steht in der `package-lock.json`. Deshalb scannt Trivy die Lockfile. Wenn das Problem in einer indirekten Bibliothek steckt, besteht die Lösung oft darin, die direkte Bibliothek zu aktualisieren, die sie mitgebracht hat.

## Was ich dank des Trivy-Berichts gefunden habe

Ja, die Projekte hatten kritische Schwachstellen. Die meisten steckten im Web-Framework und in den Login-Bibliotheken der Frontend-Apps, und für jede gab es schon eine behobene Version. Ein Projekt kam mit null zurück. Sie zu beheben bedeutet, Bibliotheken zu aktualisieren und danach die Apps zu testen, also ist das eine eigene Folgeaufgabe.

## Was Trivy nicht sehen kann

Fehler in dem Code, den wir selbst schreiben (dafür braucht man **SAST**), und Probleme, die erst auftreten, wenn die App läuft (dafür braucht man **DAST**).

## Was ich mir merke

- Eine Build-Pipeline ist ein Fließband für Code. CI prüft den Code, CD liefert ihn aus.
- **Trivy** ist hauptsächlich SCA: Es prüft unsere Bibliotheken, dazu Secrets und Konfigurationsdateien. Unseren eigenen Code prüft es nicht.
- Ein grüner Haken bedeutet nur, dass der Scan gelaufen ist. Den Bericht lesen.
- Die Spalte „Fixed Version“ ist die To-do-Liste.
- An einem Projekt beweisen, dann ausrollen.
- Nur die Dateien committen, die man ändern wollte.

Der nächste Schritt für das Team ist, die CRITICAL-Funde so schnell wie möglich zu beheben. Danach sollte das Team entscheiden, ob ein CRITICAL-Fund den Build fehlschlagen lassen und das Mergen blockieren soll, statt nur gemeldet zu werden.
