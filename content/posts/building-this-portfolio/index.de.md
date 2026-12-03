---
title: "Was ich heute gelernt habe: Dieses Portfolio mit Hugo und GitHub Pages bauen"
date: 2026-12-03
description: "Statische Website-Generatoren, Themes als Git-Submodule, eine zweisprachige Website, ein datenschutzfreundlicher Lebenslauf und automatisches Deployment auf GitHub Pages mit GitHub Actions."
tags: ["hugo", "github pages", "github actions", "Webentwicklung"]
---

## Die Aufgabe

Meine nächste Aufgabe war persönlich: **mein eigenes Portfolio mit Blog bauen**, es in ein öffentliches Repository auf meinem GitHub legen und mit **GitHub Pages** veröffentlichen. Es sollte meine Informationen, meine Projekte und meine Blogbeiträge enthalten, also die, die man auf dieser Website lesen kann. Das Beispiel, das ich bekommen habe, war mit **Hugo** und dem Theme **PaperMod** gebaut, und ich durfte meins persönlicher gestalten.

Diese Website ist das Ergebnis. Hier erkläre ich, wie sie funktioniert und was ich beim Bauen gelernt habe.

## Statische vs. dynamische Websites

Die Apps, an denen ich im Praktikum arbeite, sind **dynamisch**: Wenn man eine Seite öffnet, führt ein Server Code aus, liest eine Datenbank und baut die Seite genau in diesem Moment.

Ein Portfolio braucht das nicht. Meine Projekte und Beiträge ändern sich nicht zwischen zwei Besuchern. Deshalb ist diese Website **statisch**: Alle Seiten werden **einmal** im Voraus gebaut, als einfache HTML-Dateien. Der Server muss nur noch Dateien ausliefern.

Warum das großartig ist:

- **Schnell**: Beim Besuch läuft kein Code, es werden nur Dateien geschickt.
- **Sicher**: keine Datenbank und kein Login, also fast nichts, was man angreifen könnte.
- **Kostenloses Hosting**: GitHub Pages hostet statische Dateien kostenlos.

## Was Hugo macht

**Hugo** ist ein **Generator für statische Websites**. Ich schreibe meine Inhalte in **Markdown** (einfacher Text mit `#` für Überschriften und `**` für Fettdruck), und Hugo macht daraus eine komplette Website mit Menüs, Listen, Tags, RSS und Suche.

Jede Seite beginnt mit einem kleinen Block namens **Front Matter**, den Einstellungen der Seite:

```yaml
---
title: "Was ich heute gelernt habe: Mein erster Pull Request"
date: 2026-11-30
description: "Branch, Commit, Push, Pull Request..."
tags: ["git", "github"]
---
```

Hugo liest ihn, um den Titel zu kennen, die Beiträge nach Datum zu sortieren, die Tag-Seiten zu bauen und die Vorschaukarten zu füllen.

Das Projekt ist in wenige Ordner aufgeteilt:

```
content/     meine Seiten und Blogbeiträge (Markdown)
data/        meine Projekte als strukturierte Daten (YAML)
layouts/     meine eigenen Templates, die die des Themes überschreiben
assets/      mein CSS und mein Foto (Hugo verarbeitet sie)
static/      Dateien, die unverändert kopiert werden (Lebenslauf, Favicon)
themes/      das Theme PaperMod
hugo.yaml    die Konfiguration der ganzen Website
```

## Das Theme als Git-Submodul

Das Theme ist nicht in mein Repository kopiert. Es ist als **Git-Submodul** eingebunden: ein Verweis auf ein anderes Repository, festgepinnt auf **einen exakten Commit**.

```bash
git submodule add https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod
```

Das ist dieselbe Idee, die ich beim Festpinnen von GitHub Actions und Bibliotheken gelernt habe: Wenn sich das Theme morgen ändert, ändert sich meine Website nicht überraschend. Ich entscheide, wann ich aktualisiere.

Um es anzupassen, **bearbeite ich nie die Dateien des Themes**. Hugo schaut zuerst in meinen Ordner `layouts/`: Wenn ich dort eine Datei mit demselben Namen wie eine Theme-Datei anlege, gewinnt meine. So habe ich meine eigene Startseite gebaut, mit dem großen Einstiegsbereich, den Karten und den neuesten Beiträgen, und meine eigenen Farben und Schriften in `assets/css/extended/` festgelegt.

## Projekte als Daten, nicht als Seiten

Meine Projekte habe ich nicht von Hand in HTML geschrieben. Sie stehen in einer einzigen Datendatei, `data/projects.yaml`, mit Titel, Zusammenfassung, wichtigsten Punkten und Technologien, in beiden Sprachen. Ein kleines Template macht aus jedem Eintrag eine Karte. Um ein neues Projekt hinzuzufügen, schreibe ich ein paar Zeilen YAML, und es erscheint auf der Projektseite (und auf der Startseite, wenn ich es als `featured` markiere).

## Zwei Sprachen

Die Website gibt es auf **Englisch** und **Deutsch**. In Hugo ist eine Übersetzung einfach eine zweite Datei mit der Sprache im Namen:

```
about.md       →  /about/
about.de.md    →  /de/about/
```

Hugo verknüpft die beiden automatisch und zeigt im Menü einen Sprachumschalter. Die kleinen Texte der Oberfläche, wie die Beschriftungen der Buttons, stehen in `i18n/en.yaml` und `i18n/de.yaml`.

Ich lerne noch Deutsch (A1–A2), also war das Bauen dieser Website auch eine gute Übung für mich.

## Datenschutz: erst denken, dann veröffentlichen

Ein Portfolio ist absichtlich öffentlich. Genau deshalb musste ich überlegen, was ich **nicht** veröffentliche:

- Mein **Lebenslauf** auf dieser Website ist eine eigene öffentliche Version. Meine Telefonnummer und meine persönlichen Daten sind entfernt, und er nutzt eine E-Mail-Adresse, die ich für öffentliche Kontakte angelegt habe.
- Meine **Zeugnisse und Zertifikate** werden nicht veröffentlicht. Ich nenne meine Ergebnisse, nicht die Dokumente.
- Meine Blogbeiträge über das Praktikum sind **anonym**: Sie erklären, was ich gelernt habe, aber nie, worum es im Projekt des Unternehmens geht.

Was einmal online ist, kann für immer kopiert und archiviert werden. Die Regel ist also einfach: Im Zweifel weglassen.

## Automatisches Deployment mit GitHub Actions

Hier kam mein Wissen aus dem Praktikum zurück. Die Website wird von einem **GitHub-Actions-Workflow** veröffentlicht, einer Pipeline wie die, mit denen ich beim Sicherheitsscanner gearbeitet habe. Bei jedem Push auf `main`:

1. Ein Runner (ein frischer, temporärer Computer) **installiert Hugo**.
2. Er **holt den Code**, inklusive des Theme-Submoduls (`submodules: recursive`).
3. Er **baut** die Website mit `hugo --minify`, was einen Ordner `public/` voller HTML erzeugt.
4. Er **lädt** diesen Ordner als Artefakt **hoch**.
5. Ein zweiter Job **veröffentlicht** ihn auf GitHub Pages.

Die wichtigsten Teile des Workflows:

```yaml
on:
  push:
    branches: [main]

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  build:
    steps:
      - uses: actions/checkout@<gepinnter-commit>   # v7.0.1
        with:
          submodules: recursive
      - run: hugo --gc --minify
      - uses: actions/upload-pages-artifact@<gepinnter-commit>   # v5.0.0
        with:
          path: ./public
  deploy:
    needs: build
    steps:
      - uses: actions/deploy-pages@<gepinnter-commit>   # v5.0.1
```

Zwei Details, die ich dank des Praktikums jetzt verstehe:

- **`permissions`**: Der Workflow bekommt nur die Rechte, die er braucht: den Code lesen und auf Pages schreiben. Nicht mehr. Das nennt man das **Prinzip der minimalen Rechte** (Least Privilege).
- **Gepinnte Actions**: Jede fertige Action ist auf einen exakten Commit festgepinnt, damit niemand unter demselben Namen anderen Code unterschieben kann.

Das Repository heißt **`ziadbensalim.github.io`**. Dieser Name ist besonders: GitHub stellt es unter `https://ziadbensalim.github.io` bereit, der Adresse dieser Website.

## Prüfen vor dem Ausliefern

Vor dem ersten Push habe ich die Website auf meinem eigenen Computer laufen lassen:

```bash
hugo server
```

Das stellt die Website unter `http://localhost:1313` bereit und lädt die Seite bei jedem Speichern neu. Ich habe jede Seite in beiden Sprachen geprüft, im hellen und im dunklen Modus, auf einem breiten Bildschirm und in Handygröße. Es ist dieselbe Regel wie bei Bibliotheks-Updates: sich das Ergebnis wirklich ansehen, bevor man es als fertig bezeichnet.

## Was ich mir merke

- Eine **statische Website** wird einmal gebaut und als einfache Dateien ausgeliefert: schnell, sicher und kostenlos zu hosten.
- **Hugo** macht aus Markdown und Front Matter eine vollständige Website.
- Das Theme aus dem **eigenen `layouts/`** überschreiben, nie das Theme selbst bearbeiten. Es als **Submodul** festpinnen.
- **Datendateien** halten wiederkehrende Inhalte (wie Projekte) an einem Ort.
- **Datenschutz zuerst**: entscheiden, was man nicht veröffentlicht, bevor man veröffentlicht.
- Dieselben CI/CD-Ideen aus der Arbeit gelten auch für eine persönliche Website: ein Workflow, minimale Rechte, gepinnte Actions und eine Prüfung vor dem Ausliefern.

Danke fürs Lesen. Wenn du eine Frage oder eine Idee hast, findest du meine E-Mail-Adresse auf der Seite [Über mich](/de/about/).
