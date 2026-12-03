---
title: "Schnell produktiv in einer neuen Codebasis und die erste Änderung sicher ausliefern"
date: 2026-11-30
description: "Wie ich mir schnell einen Überblick über eine unbekannte Codebasis verschaffe (Apps, APIs, Statuscodes, Ports, Next.js-Routing, Umgebungsvariablen) und mit welchem Git- und Pull-Request-Workflow ich jede Änderung sicher ausliefere."
tags: ["git", "github", "Workflow", "next.js", "Webarchitektur"]
---

## Zwei Dinge zuerst

Wenn ich an einem neuen Produkt anfange, konzentriere ich mich auf zwei Dinge, bevor ich Code für Funktionen schreibe:

1. **Eine Landkarte des Systems**: welche Apps es gibt, wie sie miteinander sprechen und wo welcher Code liegt.
2. **Den Änderungs-Workflow des Teams**: wie eine Änderung von meinem Rechner in den Hauptbranch gelangt, geprüft und nachvollziehbar.

Mit diesen beiden Grundlagen kann man sich in Tausenden von Dateien zurechtfinden und schon in der ersten Woche sicher beitragen. Diese Anleitung behandelt beides, so wie ich es in der Praxis anwende.

## Teil 1: Das System kartieren

### Ein Produkt besteht aus mehreren Apps

Was Nutzer als „eine Website“ sehen, sind meist **mehrere getrennte Anwendungen**, jede in ihrem eigenen Repository:

- **Frontend-Apps** laufen im Browser: Seiten, Formulare, Buttons. In modernen Stacks werden sie meist in TypeScript mit React geschrieben.
- **Backend-Apps** (APIs oder Services) laufen auf einem Server. Sie authentifizieren Nutzer, wenden Geschäftsregeln an und lesen oder schreiben die **Datenbank**.

Das Frontend spricht nie direkt mit der Datenbank. Es schickt eine HTTP-**Anfrage** an sein Backend („speichere dieses Formular“, „gib mir mein Profil“), und das Backend schickt eine **Antwort** zurück, meist als **JSON**.

Das Erste, was ich mir in einem neuen Team notiere, sind die Paare: **Welches Frontend spricht mit welchem Backend, und welche Datenbank gehört zu welchem Backend?** Nicht jedes Frontend spricht mit jedem Backend, und genau diese Paare machen die Fehlersuche schnell.

> **Beispiel zur Eingrenzung.** Ein Nutzer füllt ein Formular aus, klickt auf „Veröffentlichen“, und der Eintrag erscheint nie. Ich öffne genau zwei Stellen: das **Frontend**, zu dem die Seite gehört, um zu prüfen, ob die Anfrage wirklich gesendet wurde, und das **Backend** dahinter, um zu prüfen, ob die Daten gespeichert wurden. Die anderen Apps sind nicht beteiligt, also schaue ich dort nicht nach. Zu wissen, wo man *nicht* suchen muss, spart genauso viel Zeit wie zu wissen, wo man suchen muss.

### Zuerst den Statuscode lesen

Jede Antwort enthält einen dreistelligen **HTTP-Statuscode**. Die erste Ziffer zeigt, welche Seite man untersuchen sollte:

| Code | Bedeutung | Wo suchen |
| --- | --- | --- |
| **2xx** (200, 201) | Erfolg | Nichts zu beheben |
| **3xx** (301, 302) | Weiterleitung | Meist erwartetes Verhalten |
| **4xx** (400, 401, 403, 404) | Fehlerhafte Anfrage: ungültige Daten, nicht angemeldet, keine Berechtigung, nicht gefunden | Meist auf der Client-Seite |
| **5xx** (500, 502, 503) | Der Server ist ausgefallen oder nicht erreichbar | Auf der Server-Seite |

Ein **500** oder **502** bedeutet, dass das Problem auf dem Server liegt, nicht im Konto des Nutzers. Ein Zurücksetzen des Passworts hilft also nicht. Besonders ein **502** bedeutet oft, dass ein Server den nächsten in der Kette nicht erreichen konnte.

### localhost und Ports

Während der Entwicklung läuft jede App auf dem eigenen Rechner und wird unter einer Adresse wie dieser geöffnet:

```
http://localhost:3000
```

- **localhost** bedeutet „dieser Computer“. Die Anfrage verlässt den Rechner nie, deshalb nützt ein `localhost`-Link niemand anderem.
- **3000** ist der **Port**. Stellen Sie sich den Computer als Gebäude vor und den Port als Wohnungsnummer. Jede laufende App braucht ihre eigene.

Zwei Apps können nicht gleichzeitig auf demselben Port lauschen. Wenn ein Team regelmäßig mehrere Frontends nebeneinander startet, gebe ich jedem einen **festen Port** in seiner `package.json`, damit sie nie kollidieren:

```json
"scripts": {
  "dev": "next dev -p 3001",
  "start": "next start -p 3001"
}
```

### In Next.js sind Ordner Routen

Mit dem **App Router** von Next.js *ist* die Ordnerstruktur die Liste der Seiten. Wer die Regeln kennt, findet jede Seite in Sekunden:

- Alles unter `app/` kann zu einer URL werden.
- Ein Ordner wird **nur dann** zu einer Seite, wenn er eine Datei `page.tsx` enthält.
- Die Ordnernamen, verbunden mit `/`, ergeben den Pfad.

```
src/app/page.tsx                    →  /
src/app/about/page.tsx              →  /about
src/app/blog/page.tsx               →  /blog
src/app/blog/[slug]/page.tsx        →  /blog/irgendetwas
```

- **`[slug]`** ist ein **dynamisches Segment**: Die Seite bekommt den Wert aus der URL (`/blog/mein-beitrag` ergibt `slug = "mein-beitrag"`), sodass eine Datei Tausende von Seiten bedient.
- Ein Ordner in **runden Klammern**, wie `(home)`, ist eine **Route Group**: Er ordnet Dateien, erscheint aber nicht in der URL. `src/app/(home)/pricing/page.tsx` ist einfach `/pricing`.
- **`layout.tsx`** umschließt alle Seiten darunter, für gemeinsame Teile wie Kopf- und Fußzeile.

Die Seite unter `/shop/products/42` liegt also in etwa in `src/app/shop/products/[id]/page.tsx`, mit `id = "42"`.

### Wo der restliche Code liegt

Außerhalb von `app/` folgen die meisten React-Codebasen demselben Muster:

- **`components/`**: wiederverwendbare Teile der Oberfläche. `components/ui/` enthält die kleinen Bausteine: Buttons, Eingabefelder, Dialoge.
- **`lib/`**: Hilfscode ohne Oberfläche: Datumsfunktionen, Rollen und Berechtigungen, API-Clients und Konfiguration.
- **`modules/`** oder **`features/`**: größere Logikblöcke, nach Funktion gruppiert, etwa Zahlungen oder Benachrichtigungen.

Wenn ein Button überall falsch aussieht, gehe ich zu `components/ui/`. Wenn eine Berechtigungsregel falsch ist, zu `lib/`. Wenn sich eine Funktion seltsam verhält, in ihr Modul.

### Konfiguration gehört in Umgebungsvariablen

Server-Adressen, API-Schlüssel und andere Einstellungen stehen nicht fest im Code. Sie liegen in einer `.env`-Datei auf jedem Rechner und Server, und der Code liest sie über ihren Namen (`process.env.SOMETHING`). So läuft derselbe Code auf einem Laptop, einem Staging-Server und in Produktion, jeweils mit eigenen Werten.

Zwei Regeln breche ich nie:

- **Geheimnisse gehören nie in Git.** Jeder mit Zugriff auf das Repository könnte sie lesen.
- In Next.js wird jede Variable, die mit **`NEXT_PUBLIC_`** beginnt, an den Browser geschickt. Sie darf also nie ein Geheimnis enthalten.

## Teil 2: Eine Änderung mit dem Git-Workflow ausliefern

Jede Änderung, vom Tippfehler bis zur großen Funktion, nimmt denselben Weg. Hier ist er, mit einer kleinen Dokumentationsänderung als Beispiel.

### Die Begriffe

- **Repository (Repo)**: ein Projektordner, dessen gesamte Geschichte von Git verfolgt wird.
- **Lokal vs. remote**: die Kopie auf dem eigenen Rechner vs. die gemeinsame Kopie auf GitHub, standardmäßig `origin` genannt.
- **Branch**: eine isolierte Arbeitslinie. `main` ist die offizielle Version; jede Änderung entsteht auf einem eigenen Branch.
- **Commit**: ein gespeicherter Schnappschuss von Änderungen, mit einer erklärenden Nachricht.
- **Push**: die eigenen Commits zu GitHub schicken.
- **Pull Request (PR)**: die Bitte, den eigenen Branch zu prüfen und in `main` zu übernehmen.

### Schritt 1: mit einem aktuellen main beginnen

```bash
git checkout main
git pull
```

Der eigene Rechner aktualisiert sich nicht von selbst. Wer von einem veralteten `main` abzweigt, baut seine Arbeit auf einer alten Version des Projekts auf und riskiert später Konflikte. **Immer erst pullen, dann branchen.**

### Schritt 2: einen Branch mit klarem Namen erstellen

```bash
git checkout -b docs/update-readme
```

`-b` erstellt den Branch und wechselt zu ihm. Ein Präfix zeigt den Reviewern, welche Art von Änderung sie erwartet:

- `docs/` für Dokumentation
- `feat/` für eine neue Funktion
- `fix/` für eine Fehlerbehebung
- `chore/` für Wartung, etwa Abhängigkeits-Updates oder Konfiguration

Ein neuer Branch ist zunächst eine exakte Kopie von `main`. Er weicht erst ab, wenn man auf ihm etwas committet.

### Schritt 3: ändern und prüfen, was Git sieht

```bash
git status
```

Geänderte Dateien erscheinen in Rot: geändert, aber noch nicht für den nächsten Commit ausgewählt. Ich führe `git status` vor und nach jedem Schritt aus. Es kostet nichts und verhindert die meisten Fehler.

### Schritt 4: genau das vormerken, was gemeint ist, dann committen

```bash
git add README.md
git commit -m "docs: update README"
```

Committen läuft absichtlich in zwei Schritten:

1. `git add` legt Dateien in die **Staging Area**, die Liste der Änderungen für den nächsten Commit (in Grün angezeigt).
2. `git commit` speichert alles Vorgemerkte als einen Schnappschuss.

So kann man auswählen. Wenn man drei Dateien angefasst hat, aber nur zwei zur Aufgabe gehören, kommen nur diese beiden hinein. Deshalb merke ich explizite Pfade vor statt `git add .`, das alles mitnimmt, auch generierte Dateien und fremde lokale Änderungen.

Nach dem Commit sollte `git status` *„nothing to commit, working tree clean“* melden.

### Schritt 5: den Branch pushen

```bash
git push -u origin docs/update-readme
```

`-u` verknüpft den lokalen Branch mit dem auf GitHub, sodass spätere Pushes nur noch `git push` brauchen. Git bestätigt dann: *„Your branch is up to date with 'origin/docs/update-readme'“*.

### Schritt 6: den Pull Request öffnen

Auf GitHub wählt man **Compare & pull request** (oder im Terminal `gh pr create`):

- **Base**-Branch: `main`, wohin die Änderung soll.
- **Compare**-Branch: der eigene Branch, woher die Änderung kommt.
- Ein klarer **Titel** und eine **Beschreibung**, die erklärt, was sich geändert hat, warum und wie es geprüft wurde.

Ein Teammitglied prüft den PR Zeile für Zeile, kommentiert und merged ihn in `main`, sobald alles stimmt. Erst dann ist die Änderung offiziell Teil des Produkts.

### Eine Schutzmaßnahme: prüfen, wo man ist

Teams haben oft mehrere ähnlich aussehende Repositories, und Git erstellt bereitwillig Branch, Commit und PR im falschen. Bevor ich etwas ändere, prüfe ich:

```bash
pwd             # in welchem Ordner bin ich?
git remote -v   # welches GitHub-Repository ist das?
git branch      # auf welchem Branch bin ich?
```

### Warum sich der Workflow lohnt

- **`main` bleibt stabil.** Halbfertige Arbeit landet dort nie.
- **Jede Änderung wird geprüft.** Ein zweites Paar Augen findet Probleme, bevor die Nutzer sie finden.
- **Jede Änderung ist erklärt.** Monate später kann jeder sehen, was sich geändert hat, wer es geändert hat und warum.
- **Jede Änderung lässt sich rückgängig machen.** Ein einzelner Commit kann zurückgenommen werden, ohne den Rest anzufassen.

## Checkliste

- Festhalten, **welches Frontend mit welchem Backend spricht** und welche Datenbank zu welchem Backend gehört.
- Zuerst den **Statuscode** lesen: 4xx weist auf die Anfrage hin, 5xx auf den Server.
- Jeder lokalen App einen eigenen **Port** geben.
- In Next.js sind **Ordner Routen**: `page.tsx` macht eine Seite, `[eckige Klammern]` sind dynamisch, `(runde Klammern)` sind unsichtbar.
- Geheimnisse in `.env` aufbewahren, nie in Git und nie in einer `NEXT_PUBLIC_`-Variable.
- Vor dem Branchen `git pull`, eine Aufgabe pro Branch, explizite Pfade vormerken und jeden PR klar beschreiben.
