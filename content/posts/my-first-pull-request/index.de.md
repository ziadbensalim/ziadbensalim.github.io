---
title: "Was ich heute gelernt habe: Mein erster Pull Request"
date: 2026-11-30
description: "Branch, Commit, Push, Pull Request: der Git-Workflow, den jedes Team benutzt, Schritt für Schritt erklärt anhand meines allerersten Beitrags."
tags: ["Praktikum", "git", "github", "Einsteiger"]
---

## Die Aufgabe

Meine erste echte Aufgabe als Praktikant sah winzig aus: **einen neuen Branch erstellen, die README ändern, committen, pushen und einen Pull Request öffnen.** Die README ist einfach die Textdatei, die ein Projekt auf seiner GitHub-Seite erklärt.

Die Änderung selbst hat eine Minute gedauert. Aber das Ziel war nicht die README. Das Ziel war, den **Workflow** zu lernen, dem jede Änderung im Team folgt, vom Tippfehler bis zur großen neuen Funktion. Und ich musste jeden Git-Befehl selbst eintippen, im Terminal von VS Code, damit ich ihn wirklich verstehe.

## Zuerst die Begriffe

- **Repository (Repo)**: ein Projektordner, dessen gesamte Geschichte von Git verfolgt wird. Jede Änderung wird gespeichert, mit dem Wer und dem Warum.
- **Lokal vs. remote**: Die Kopie auf meinem Laptop ist das **lokale** Repository. Die Kopie auf GitHub, die das ganze Team teilt, ist das **Remote**. Sein Standardname ist `origin`.
- **Branch**: eine eigene Arbeitslinie. `main` ist die offizielle Version. Wenn ich etwas ändern will, erstelle ich meinen eigenen Branch und arbeite dort, und `main` bleibt unberührt, bis meine Änderung genehmigt ist.
- **Commit**: ein gespeicherter Schnappschuss meiner Änderungen, mit einer Nachricht, die sie erklärt.
- **Push**: meine Commits vom Laptop zu GitHub schicken.
- **Pull Request (PR)**: eine Bitte an das Team: „Ich habe diese Änderungen auf meinem Branch gemacht, bitte prüft sie und übernehmt sie in `main`.“

## Schritt 1: mit einem aktuellen main beginnen

```bash
git checkout main
git pull
```

`git checkout main` wechselt auf den Branch `main`. `git pull` lädt die neuesten Änderungen herunter, die meine Teamkollegen zu GitHub gepusht haben.

Warum zuerst? Weil sich mein Laptop nicht von selbst aktualisiert. Wenn ich von einem alten `main` aus starte, baut mein Branch auf einer veralteten Version des Projekts auf. Später können meine Änderungen mit Arbeit kollidieren, die schon passiert ist, und das Team weiß nicht mehr, welche Version die richtige ist. **Immer erst pullen, dann branchen.**

## Schritt 2: meinen Branch erstellen

```bash
git checkout -b docs/update-readme
```

`-b` bedeutet: „einen neuen Branch erstellen und zu ihm wechseln“. Der Name folgt einer verbreiteten Konvention: ein **Präfix**, das die Art der Änderung angibt, dann eine kurze Beschreibung.

- `docs/` für Dokumentation
- `feat/` für eine neue Funktion
- `fix/` für eine Fehlerbehebung
- `chore/` für Wartung (Bibliotheken aktualisieren, Konfiguration)

Eine Frage, die mir hier gestellt wurde: *Unterscheidet sich der neue Branch von main?* Nein. In diesem Moment ist er eine exakte Kopie von `main`. Er wird erst anders, wenn ich etwas auf ihm committe.

## Schritt 3: die Änderung machen und prüfen

Ich habe die README in VS Code bearbeitet und dann Git gefragt, was es sieht:

```bash
git status
```

Git hat geantwortet, dass `README.md` **geändert** (modified) ist, in Rot angezeigt. Rot bedeutet: „geändert, aber noch nicht für den nächsten Commit ausgewählt“.

## Schritt 4: vormerken und committen

```bash
git add README.md
git commit -m "docs: update README"
```

Committen läuft in zwei Schritten, und das war neu für mich:

1. `git add` legt eine Datei in die **Staging Area**: die Liste der Änderungen, die in den nächsten Commit kommen. Nach `git add` zeigt `git status` die Datei in Grün.
2. `git commit` nimmt alles aus der Staging Area und speichert es als einen Schnappschuss, mit meiner Nachricht.

Warum zwei Schritte? Weil ich nicht immer alles committen will, was ich geändert habe. Vielleicht habe ich drei Dateien bearbeitet, aber nur zwei gehören zu dieser Aufgabe. Mit dem Staging kann ich auswählen. Deshalb benutze ich lieber `git add <Datei>` mit dem genauen Pfad statt `git add .`, das einfach alles hinzufügt.

Danach habe ich wieder `git status` ausgeführt. Bevor ich Enter gedrückt habe, habe ich die Antwort vorhergesagt: *„nothing to commit, working tree clean“*, weil alles, was ich geändert hatte, jetzt im Commit steckte. Ich lag richtig, und dieses kleine Vorhersage-Spiel hat mir sehr geholfen zu verstehen, was jeder Befehl wirklich tut.

## Schritt 5: den Branch pushen

```bash
git push -u origin docs/update-readme
```

Das schickt meinen Branch und seinen Commit zu GitHub (`origin`). Die Option `-u` verbindet meinen lokalen Branch mit dem auf GitHub, sodass beim nächsten Mal ein einfaches `git push` reicht.

Danach sagte `git status`: *„Your branch is up to date with 'origin/docs/update-readme'“*. Mit anderen Worten: GitHub hat genau das, was ich habe.

## Schritt 6: den Pull Request öffnen

Auf GitHub erschien ein gelbes Banner: *„docs/update-readme had recent pushes“*, mit einem Button **Compare & pull request**. Ein Pull Request braucht:

- einen **Base**-Branch (wohin die Änderung soll): `main`.
- einen **Compare**-Branch (woher die Änderung kommt): meinen Branch.
- einen klaren **Titel** und eine **Beschreibung**: was ich geändert habe und warum.

Man kann das auch im Terminal mit der GitHub CLI machen: `gh pr create`.

Danach **prüft** (reviewt) ein Teamkollege den PR. Er liest die Änderungen Zeile für Zeile, kommentiert, stellt Fragen, und wenn alles passt, **merged** er ihn in `main`. Erst dann ist meine Änderung offiziell Teil des Projekts.

## Der Fehler, den ich fast gemacht hätte

Das Team hat mehrere Repositories, und im Terminal sehen sie alle ähnlich aus. Einmal hätte ich fast die README im **falschen Repository** bearbeitet. Git hätte mich nicht aufgehalten: Es hätte fröhlich den Branch, den Commit und sogar den PR erstellt, nur eben im falschen Projekt.

Jetzt prüfe ich, bevor ich etwas ändere, wo ich bin:

```bash
pwd             # in welchem Ordner bin ich?
git remote -v   # welches GitHub-Repository ist das?
git branch      # auf welchem Branch bin ich?
```

## Warum sich dieser Workflow lohnt

Anfangs fühlten sich sechs Schritte für eine README-Änderung zu viel an. Dann habe ich verstanden, was sie schützen:

- **`main` bleibt stabil.** Halbfertige Arbeit macht ihn nicht kaputt.
- **Jede Änderung wird geprüft.** Ein zweites Paar Augen findet Fehler, bevor die Nutzer sie finden.
- **Jede Änderung ist erklärt.** Monate später kann jeder sehen, was sich geändert hat, wer es geändert hat und warum.
- **Änderungen lassen sich rückgängig machen.** Wenn etwas schiefgeht, kann man einen Commit zurücknehmen, ohne den Rest anzufassen.

## Was ich mir merke

- `git pull` auf `main`, **bevor** ich einen Branch erstelle.
- Eine Aufgabe = ein Branch, mit einem klaren Präfix wie `docs/`, `feat/` oder `fix/`.
- `git status` kostet nichts. Vor und nach jedem Schritt ausführen.
- `git add` wählt aus, `git commit` speichert, `git push` teilt.
- Ein Pull Request ist ein Gespräch mit dem Team, nicht nur ein Button.
- Prüfen, in welchem Repository ich bin, bevor ich etwas ändere.

Jede größere Aufgabe, die ich danach gemacht habe, vom Einbau eines Sicherheitsscanners bis zum Aktualisieren von Bibliotheken, folgte genau diesen sechs Schritten.
