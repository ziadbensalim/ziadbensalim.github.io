---
title: "Deine erste Woche in einer großen Codebasis: erst orientieren, dann sicher ausliefern"
date: 2026-11-30
lastmod: 2026-12-12
description: "Expertentipps für eine neue Codebasis: erst die Karte zeichnen, dann coden, wissen, wo man nicht suchen muss, Statuscodes als Wegweiser nutzen, den Ordnerbaum als Seitenplan lesen, Geheimnisse aus Git heraushalten und eine einfache Git-Routine, die jede Änderung sicher macht."
tags: ["git", "Workflow", "next.js", "Web-Architektur"]
---

In ein Team mit Tausenden von Dateien zu kommen fühlt sich an, als würde man ohne Karte in einer fremden Stadt abgesetzt. Die gute Nachricht: Du musst nicht alles lesen. Du brauchst zwei Dinge: eine **Karte** des Systems und einen **sicheren Weg**, Änderungen zu machen. Das sind die Gewohnheiten, die ich in jeder neuen Codebasis nutze.

## Teil 1: Orientieren

### 1. Ein Produkt besteht aus mehreren Apps, also zeichne zuerst die Karte

Was Nutzer als „eine Website“ sehen, sind meistens mehrere getrennte Apps:

- **Frontends** laufen im Browser: Seiten, Formulare, Knöpfe.
- **Backends** laufen auf einem Server: Sie melden Leute an, wenden die Regeln an und lesen und schreiben die **Datenbank**.

Das Frontend fasst die Datenbank nie direkt an. Es schickt eine Anfrage an sein Backend („speichere dieses Formular“), und das Backend antwortet.

**Probier das:** Schreib am ersten Tag auf, **welches Frontend mit welchem Backend spricht und welche Datenbank zu welchem Backend gehört.** Nicht jedes Frontend spricht mit jedem Backend, und genau diese Paare zu kennen macht die Fehlersuche schnell.

### 2. Wisse, wo du *nicht* suchen musst

Angenommen, ein Nutzer klickt auf **Veröffentlichen**, und der Eintrag erscheint nie. Mit der Karte öffne ich genau zwei Stellen: das Frontend, dem die Seite gehört (wurde die Anfrage überhaupt gesendet?), und das Backend dahinter (wurde gespeichert?). Alle anderen Apps sind unschuldig, also verschwende ich dort keine Zeit.

Zu wissen, wo man nicht suchen muss, spart genauso viel Zeit wie zu wissen, wo man suchen muss.

### 3. Lass dich vom Statuscode leiten

Jede Antwort eines Servers trägt einen dreistelligen Statuscode. Die erste Ziffer sagt dir, auf welcher Seite du suchen musst:

| Code | Bedeutung | Schau dir an |
| --- | --- | --- |
| **2xx** | Hat geklappt | Nichts zu beheben |
| **3xx** | Weiterleitung | Meistens so gewollt |
| **4xx** | Fehlerhafte Anfrage: falsche Daten, nicht angemeldet, nicht erlaubt, nicht gefunden | Die Anfrage, meistens das Frontend |
| **5xx** | Der Server ist ausgefallen oder nicht erreichbar | Den Server |

Zwei Tipps aus der Praxis: Bei einem **500** hilft es nichts, das Passwort des Nutzers zurückzusetzen, denn das Problem liegt nicht an seinem Konto. Und ein **502** heißt oft, dass ein Server den nächsten in der Kette nicht erreicht hat.

### 4. Eine App, ein Port

Beim Entwickeln laufen Apps auf deinem eigenen Rechner, unter Adressen wie `http://localhost:3000`. **localhost** heißt „dieser Computer“ (deshalb nützt ein localhost-Link niemand anderem), und **3000** ist der **Port**. Stell dir den Computer als Haus vor und den Port als Wohnungsnummer.

Zwei Apps können nicht in derselben Wohnung wohnen. Wenn dein Team mehrere Frontends nebeneinander laufen lässt, gib jedem einen **festen Port** im Startskript, etwa `next dev -p 3001`, damit sie sich nie in die Quere kommen.

### 5. In Next.js ist der Ordnerbaum der Seitenplan

Mit dem App Router von Next.js *sind* die Ordner die Seiten. Lern vier Regeln, und du findest jede Seite in Sekunden:

- Ein Ordner wird **nur dann** zu einer Seite, wenn er eine `page.tsx` enthält.
- Ein Ordner in **eckigen Klammern**, etwa `[id]`, ist ein Teil der URL, der sich ändert. Eine Datei bedient Tausende Seiten.
- Ein Ordner in **runden Klammern**, etwa `(home)`, ordnet Dateien, taucht aber nicht in der URL auf.
- **`layout.tsx`** umschließt jede Seite darunter, für gemeinsame Teile wie den Kopfbereich.

Die Seite `/shop/products/42` liegt also in `app/shop/products/[id]/page.tsx`. Lies die URL wie einen Pfad.

### 6. Lern die Stadtviertel kennen

Außerhalb der Seiten folgen die meisten React-Projekte demselben Muster:

- **`components/ui/`**: kleine Bausteine wie Knöpfe, Eingabefelder und Dialoge.
- **`lib/`**: Helfer ohne Oberfläche, etwa für Datumswerte, Rollen und Rechte, und der Code, der die API aufruft.
- **`modules/`** oder **`features/`**: größere Logikblöcke, ein Ordner pro Funktion.

Ein Knopf sieht überall falsch aus? `components/ui/`. Eine Rechteregel stimmt nicht? `lib/`. Eine Funktion spinnt? Ihr Modul.

### 7. Einstellungen stehen in Umgebungsvariablen, und Geheimnisse reisen nie mit

Serveradressen und Schlüssel stehen nicht im Code. Sie stehen in einer `.env`-Datei auf jedem Rechner, damit derselbe Code auf deinem Laptop und in der Produktion mit unterschiedlichen Werten läuft.

Zwei Regeln, die ich nie breche:

- **Geheimnisse kommen nie in Git.** Jeder mit Zugriff auf das Repository könnte sie lesen.
- In Next.js wird alles, was mit **`NEXT_PUBLIC_`** beginnt, an den Browser geschickt. Pack dort **nie** ein Geheimnis hinein.

## Teil 2: Sicher ausliefern

Jede Änderung, vom Tippfehler bis zur großen Funktion, sollte denselben Weg gehen. Hier ist die ganze Routine:

```bash
git checkout main && git pull          # mit der neuesten Version starten
git checkout -b fix/kurzer-klarer-name # eine Aufgabe, ein Branch
git status                             # was sieht Git?
git add pfad/zur/datei                 # genau das vormerken, was du meinst
git commit -m "fix: was und warum"
git push -u origin fix/kurzer-klarer-name
```

Und die Gewohnheiten, die sie funktionieren lassen:

### 8. Erst pullen, dann branchen

Dein Rechner aktualisiert sich nicht von selbst. Wenn du von einem alten `main` abzweigst, baust du auf einer alten Version des Projekts und lädst dir später Konflikte ein.

### 9. Eine Aufgabe, ein Branch, ein Name, der sagt, was es ist

Beginne Branch-Namen mit der Art der Änderung: `feat/` für eine Funktion, `fix/` für einen Fehler, `docs/` für Dokumentation, `chore/` für Wartung. Reviewer wissen dann schon vor dem Öffnen, was sie erwartet.

### 10. Mach `git status` zum Reflex

Führ es vor und nach jedem Schritt aus. Es kostet nichts und verhindert die meisten Fehler.

### 11. Merk Dateien mit Namen vor, nicht mit `git add .`

Den Vormerkbereich gibt es, damit du auswählen kannst. `git add .` schnappt sich alles, auch erzeugte Dateien und die fremde Änderung, die du vergessen hast. Nenne die Dateien, die zur Aufgabe gehören.

### 12. Prüf, wo du bist, bevor du etwas änderst

Teams haben oft mehrere Repositories, die gleich aussehen, und Git lässt dich gern ins falsche committen. Bevor du anfängst: `pwd` (welcher Ordner?), `git remote -v` (welches Repository?), `git branch` (welcher Branch?).

### 13. Schreib Pull Requests, die ein Reviewer ohne Rückfragen freigeben kann

Sag, **was** sich geändert hat, **warum** und **wie du es geprüft hast**. Ein Reviewer, der nichts nachfragen muss, gibt schneller frei, und in sechs Monaten erklärt diese Beschreibung die Änderung jemand anderem.

### Warum sich das alles lohnt

- **`main` bleibt stabil**: Halbfertiges landet nie dort.
- **Jede Änderung sieht ein zweites Paar Augen**, bevor Nutzer sie sehen.
- **Jede Änderung ist erklärt**: Jeder kann sehen, was, wer und warum.
- **Jede Änderung lässt sich einzeln rückgängig machen.**

## Die Kurzfassung

- Zeichne die Karte: **welches Frontend mit welchem Backend spricht** und welche Datenbank zu welchem gehört.
- Wisse, **wo du nicht suchen musst**.
- Lies zuerst den **Statuscode**: 4xx zeigt auf die Anfrage, 5xx auf den Server.
- **Eine App, ein Port.**
- In Next.js sind **Ordner Seiten**: `page.tsx` macht eine Seite, `[eckige Klammern]` ändern sich, `(runde Klammern)` sind unsichtbar.
- Geheimnisse stehen in `.env`, **nie in Git** und nie in `NEXT_PUBLIC_`.
- Pullen, branchen, `git status`, Dateien mit Namen vormerken, und Pull Requests schreiben, die die Fragen des Reviewers vorab beantworten.
