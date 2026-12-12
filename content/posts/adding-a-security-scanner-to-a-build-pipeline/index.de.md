---
title: "Sicherheits-Scans in deiner Pipeline: 9 Dinge, die jeder Entwickler wissen sollte"
date: 2026-12-01
lastmod: 2026-12-12
description: "Expertentipps für Abhängigkeits-Scans in der CI: die Pipeline verstehen, wissen, was der Scanner nicht sieht, Actions festpinnen, den Bericht aufbewahren, hinter den grünen Haken schauen, erst an einem Repository beweisen und Builds erst blockieren, wenn der Rückstand abgearbeitet ist."
tags: ["Sicherheit", "ci-cd", "github actions", "trivy"]
---

Dieses Setup sehe ich oft: Jeder Push wird automatisch veröffentlicht, aber nichts prüft den Code vorher. Das Ausliefern ist automatisiert, die Qualitätskontrolle nicht. Also geht alles live, was gepusht wird, auch Bibliotheken mit bekannten Sicherheitslücken.

Ich habe fünf Repositories ihre erste automatische Prüfung gegeben: einen Scan jedes Pushs auf bekannte Schwachstellen, mit **Trivy** als **GitHub Action**. Das hier würde ich jedem sagen, der dasselbe vorhat.

## 1. Versteh die Pipeline, bevor du etwas hinzufügst

Eine Build-Pipeline ist ein Fließband für Code. Jede Station erledigt eine Aufgabe, und der Code geht nur weiter, wenn er besteht:

**Code holen → installieren → bauen → testen → scannen → ausliefern**

Warum automatisieren? Weil Menschen Schritte auslassen, wenn sie es eilig haben. Eine Pipeline führt bei jeder Änderung dieselben Prüfungen aus.

Zwei Begriffe, die du oft hören wirst:

- **CI** (Continuous Integration) fragt: *Ist dieser Code in Ordnung?* Sie baut, testet und scannt jeden Push.
- **CD** (Continuous Delivery oder Deployment) sagt: *Dann liefere ihn aus.*

Ein Projekt mit CD, aber ohne CI liefert aus, was auch immer gepusht wurde. Genau diese Lücke beginnt ein Scanner zu schließen.

## 2. Wisse, was dein Scanner sieht und was nicht

Zuerst zwei Begriffe in einfachen Worten. Eine **Abhängigkeit** ist eine Bibliothek, die du installierst, statt den Code selbst zu schreiben. Eine **bekannte Schwachstelle** ist eine Sicherheitslücke, die schon jemand gefunden und veröffentlicht hat, mit einer Kennung wie `CVE-2026-12345`. Ein Abhängigkeits-Scanner vergleicht deine Bibliotheksversionen mit diesen öffentlichen Listen.

Es gibt mehrere Arten von Sicherheits-Scannern, und jede schaut auf etwas anderes:

| Scanner-Art | Schaut auf | Trivy? |
| --- | --- | --- |
| **SCA** (Kompositionsanalyse) | die Bibliotheken, die du installierst | **ja, seine Hauptaufgabe** |
| Secret-Scan | versehentlich eingecheckte Passwörter oder Schlüssel | ja |
| Konfigurations-Scan | Dockerfiles und andere Konfigurationsdateien | ja |
| **SAST** (statische Analyse) | deinen eigenen Code | nein |
| **DAST** (dynamische Analyse) | die laufende App, von außen angegriffen | nein |

**Regel:** Ein sauberer Trivy-Bericht heißt *deine Bibliotheken haben keine bekannten Probleme*. Er heißt **nicht**, dass deine App sicher ist. Dein eigener Code braucht andere Werkzeuge.

## 3. Das meiste Risiko steckt in Code, den du nie ausgesucht hast

Jede Bibliothek, die du installierst, bringt ihre eigenen Bibliotheken mit, und die bringen wieder ihre mit. Die meisten davon hast du nie ausgewählt, aber sie sind alle installiert. Die vollständige Liste mit genauen Versionen steht in `package-lock.json`, und genau diese Datei liest der Scanner.

Wundere dich also nicht, wenn ein kritischer Befund in einem Paket steckt, von dem du nie gehört hast. Die Lösung ist oft, die Bibliothek zu aktualisieren, die **du** ausgesucht hast und die es mitgebracht hat. (Mehr dazu im [nächsten Beitrag](../fixing-every-critical-vulnerability/).)

## 4. Pinne jede Action an einen Commit, nicht an einen Tag

Ein Workflow nutzt fertige Actions, etwa „Code auschecken“ oder „Trivy ausführen“. Du kannst sie über einen Tag (`v0.36.0`) oder über einen Commit ansprechen:

```yaml
- uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25 # v0.36.0
```

Ein Tag kann später auf anderen Code umgebogen werden. Eine Commit-ID nicht. Bei einem **Sicherheits**werkzeug in deiner Pipeline zählt dieser Unterschied. Schreib die Version als Kommentar dazu, damit man sie trotzdem lesen kann.

## 5. Bewahre den Bericht auf, denn die Maschine vergisst alles

GitHub führt deinen Workflow auf einer frischen, temporären Maschine aus und zerstört sie nach dem Job, samt aller Dateien. Speichere den Bericht also: Schreib ihn als **JSON** und lade ihn als **Artefakt** hoch, eine Datei, die auf der Seite des Laufs aufbewahrt wird (standardmäßig 90 Tage).

Nutze beide Formate: eine **Tabelle** im Log für Menschen und **JSON** für Werkzeuge und Dashboards.

## 6. Ein grüner Haken heißt nicht „keine Schwachstellen“

Standardmäßig **meldet** Trivy Probleme, lässt den Lauf aber nicht **fehlschlagen**. Ein grüner Haken heißt also nur: *Der Scan ist gelaufen.* Öffne das Log und lies es.

Die nützlichste Spalte ist **Fixed Version**: die Version, die das jeweilige Problem behebt. Diese Spalte ist deine To-do-Liste. Arbeite dich von oben nach unten durch die Schweregrade: CRITICAL, HIGH, MEDIUM, LOW.

## 7. Beweise es an einem Repository, dann rolle es aus

Im ersten Repository stecken die Überraschungen. Bring es dort vollständig zum Laufen und verteile dann dieselbe Datei auf die anderen, **eins nach dem anderen**, und prüf jeden Lauf, bevor du weitermachst. Der Rest sollte schnell und langweilig sein, und genau das willst du.

Und committe nur die Workflow-Datei, mit ihrem genauen Pfad vorgemerkt, damit keine fremde lokale Änderung mitfährt.

## 8. Erzähl die Geschichte im Pull Request

Lass den Reviewer nicht in Logs wühlen. Schreib das Ergebnis in die Beschreibung: Summen pro Schweregrad, die kritischen Befunde und die Versionen, die sie beheben. Er sieht das Risiko auf einen Blick und kann mit gutem Gefühl freigeben.

Bei meinem Rollout hatten drei der fünf Repositories **kritische** Befunde, vor allem im Web-Framework und in den Login-Bibliotheken. Für jeden einzelnen gab es schon eine behobene Version.

## 9. Blockiere den Build erst, wenn der Rückstand abgearbeitet ist

Es ist verlockend, den Scan ab dem ersten Tag den Build fehlschlagen zu lassen. Lass es. Mit 17 wartenden kritischen Befunden wird jeder Build rot, und die Leute lernen schnell, Rot zu ignorieren.

Arbeite zuerst den Rückstand ab. **Dann** mach den Scan streng:

```yaml
severity: CRITICAL
ignore-unfixed: true   # nur fehlschlagen, wenn es wirklich eine Lösung gibt
exit-code: "1"
```

Mit einem Branch-Schutz, der diese Prüfung verlangt, lässt sich ein Pull Request, der eine behebbare kritische Schwachstelle einschleppt, nicht mehr mergen.

## Die Kurzfassung

- Eine Pipeline ist ein Fließband: **CI prüft, CD liefert aus**.
- Trivy prüft vor allem deine **Bibliotheken**. Ein sauberer Bericht ist keine sichere App.
- Das meiste Risiko steckt in **indirekten** Bibliotheken, die du nie ausgesucht hast.
- **Actions an Commits pinnen**, nicht an Tags.
- **Den JSON-Bericht** als Artefakt speichern; die Maschine vergisst alles.
- **Grün heißt „der Scan ist gelaufen“.** Lies den Bericht und nutze „Fixed Version“ als To-do-Liste.
- Erst an **einem Repository** beweisen, dann eins nach dem anderen ausrollen.
- Die Ergebnisse **in die PR-Beschreibung** schreiben.
- **Den Build bei CRITICAL fehlschlagen lassen** erst, wenn der Rückstand abgearbeitet ist.
