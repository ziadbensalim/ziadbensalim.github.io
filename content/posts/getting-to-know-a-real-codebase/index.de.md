---
title: "Was ich heute gelernt habe: Mich in einer echten Codebasis zurechtfinden"
date: 2026-11-29
description: "Meine ersten Tage in einem echten Softwareteam: wie ein Produkt in Apps aufgeteilt ist, wie sie miteinander sprechen, was localhost und Ports sind und wie aus Ordnern Webseiten werden."
tags: ["Praktikum", "Webentwicklung", "Einsteiger", "next.js"]
---

## Die Aufgabe

In meinen ersten Tagen als Praktikant habe ich keine einzige Zeile Code geschrieben. Meine Aufgabe war einfacher und schwieriger zugleich: **das Projekt verstehen.** Es war das erste Mal, dass ich eine Codebasis geöffnet habe, die ich nicht selbst geschrieben hatte, gebaut von einem echten Team und benutzt von echten Menschen. Meine Uni-Projekte hatten vielleicht 10 Dateien. Hier waren es Tausende.

Ich habe beschlossen, sie Stück für Stück zu lernen und mich nach jedem Stück mit kleinen Fragen zu testen, zum Beispiel: „Wenn das hier kaputtgeht, wo schaue ich zuerst nach?“ Dieser Beitrag sind meine Notizen aus diesen Tagen.

## Ein Produkt ist nicht eine einzige App

Die erste Überraschung: Was Nutzer als „eine Website“ sehen, sind in Wirklichkeit **mehrere getrennte Apps**, jede in ihrem eigenen Repository (einem eigenen Code-Ordner mit eigener Versionsgeschichte).

Es gibt zwei Arten:

- **Frontend-Apps**: das, was im Browser des Nutzers läuft. Die Seiten, die Buttons, die Formulare. Meist in TypeScript mit React geschrieben.
- **Backend-Apps** (auch **APIs** oder **Services** genannt): das, was auf einem Server läuft. Sie prüfen, wer man ist, wenden die Regeln an und lesen oder schreiben die **Datenbank**.

Das Frontend spricht nie direkt mit der Datenbank. Es schickt eine **Anfrage** (Request) an das Backend („speichere dieses Formular“, „gib mir mein Profil“), und das Backend antwortet mit einer **Antwort** (Response), meistens im **JSON**-Format, einem einfachen Textformat für Daten.

Ein wichtiges Detail: Nicht jedes Frontend spricht mit jedem Backend. Jedes Frontend gehört zu seinem eigenen Backend, und jedes Backend hat seine eigene Datenbank. Zu wissen, **welche App mit welcher spricht**, ist die erste Landkarte, die man braucht.

### Meine Testfrage

> Ein Nutzer füllt ein Formular aus und klickt auf „Veröffentlichen“, aber der neue Eintrag erscheint nie. Welche Apps würdest du öffnen?

Meine Antwort: das **Frontend**, in dem die Seite liegt, um zu prüfen, ob es die Anfrage wirklich gesendet hat, und das **Backend**, mit dem diese Seite spricht, um zu prüfen, ob es die Daten wirklich in seiner Datenbank gespeichert hat. Nicht die anderen Apps, denn sie haben mit dieser Seite nichts zu tun. Zu wissen, *wo man nicht suchen muss*, spart genauso viel Zeit wie zu wissen, wo man suchen muss.

## HTTP-Statuscodes lesen

Wenn das Frontend eine Anfrage sendet, antwortet das Backend mit einem dreistelligen **Statuscode**. Ich habe gelernt, die erste Ziffer zu lesen:

| Code | Bedeutung | Wessen Problem? |
| --- | --- | --- |
| **2xx** (200, 201) | Erfolg | Niemandes, alles gut |
| **3xx** (301, 302) | Geh woanders hin (Weiterleitung) | Normales Verhalten |
| **4xx** (400, 401, 403, 404) | Die Anfrage war falsch: falsche Daten, nicht angemeldet, keine Berechtigung, nicht gefunden | Meist auf der Client-Seite |
| **5xx** (500, 502, 503) | Der Server ist abgestürzt oder nicht erreichbar | Auf der Server-Seite |

Wenn eine Seite also einen Fehler **500** oder **502** zeigt, hat es keinen Sinn, den Nutzer sein Passwort zurücksetzen zu lassen: Das Problem liegt auf dem Server. Ich schaue zuerst ins **Backend**. Ein 502 bedeutet oft, dass ein Server den nächsten gar nicht erreichen konnte.

## localhost und Ports

Um an einer App zu arbeiten, startet man sie **auf dem eigenen Computer**, mit einem Befehl wie `npm run dev`, und öffnet sie dann im Browser unter einer Adresse wie:

```
http://localhost:3000
```

- **localhost** bedeutet „dieser Computer“. Die Anfrage verlässt nie meinen Rechner.
- **3000** ist der **Port**. Wenn der Computer ein Gebäude ist, ist der Port die Wohnungsnummer. Jede laufende App braucht ihren eigenen Port.

Zwei Dinge habe ich daraus verstanden:

1. **localhost funktioniert nur für mich.** Wenn jemand anderes `localhost:3000` eintippt, zeigt das auf *seinen* Computer, wo meine App nicht läuft. Deshalb benutzen echte Nutzer einen echten Domainnamen auf einem echten Server.
2. **Zwei Apps können nicht gleichzeitig denselben Port benutzen.** Wenn ich zwei Frontends nebeneinander laufen lassen will, muss eines umziehen, zum Beispiel auf Port `3001`. Ein paar Tage später habe ich genau diese Änderung für eine unserer Apps gemacht: eine Zeile in ihrer `package.json`, `next dev -p 3001`, damit sie sich nie wieder mit der anderen streitet.

## Aus Ordnern werden Seiten

Unsere Frontends benutzen **Next.js**, ein Framework, das auf React aufbaut. In Next.js (mit dem „App Router“) **ist die Ordnerstruktur die Liste der Seiten**. Das war der Aha-Moment, der die Codebasis für mich lesbar gemacht hat.

Die Regeln sind einfach:

- Alles im Ordner `app/` kann zu einer URL werden.
- Ein Ordner wird **nur dann** zu einer Seite, wenn er eine Datei namens `page.tsx` enthält.
- Die Ordnernamen, verbunden mit `/`, ergeben die Adresse.

Zum Beispiel:

```
src/app/page.tsx                    →  /
src/app/about/page.tsx              →  /about
src/app/blog/page.tsx               →  /blog
src/app/blog/[slug]/page.tsx        →  /blog/irgendetwas
```

Die letzte Zeile ist eine **dynamische Route**. Die eckigen Klammern bedeuten: „Dieser Teil der URL kann alles sein, gib mir seinen Wert.“ Wenn man `/blog/mein-erster-beitrag` öffnet, bekommt die Seite `slug = "mein-erster-beitrag"` und lädt den richtigen Beitrag. Eine einzige Datei kann Tausende von Seiten bedienen.

Zwei weitere Konventionen, die mir begegnet sind:

- Ein Ordner in **runden Klammern**, wie `(home)`, dient nur der Ordnung. Er erscheint **nicht** in der URL. `src/app/(home)/pricing/page.tsx` ist einfach `/pricing`.
- `layout.tsx` umschließt alle Seiten darunter, für Dinge, die gleich bleiben, wie Kopf- und Fußzeile.

### Meine Testfrage

> Welche Datei zeigt die Seite `/shop/products/42`?

Antwort: etwas wie `src/app/shop/products/[id]/page.tsx`, mit `id = "42"`. Sobald man die Regel kennt, findet man jede Seite in Sekunden, ohne zu suchen.

## Wo der restliche Code liegt

Außerhalb von `app/` folgen die Ordner einem Muster, das die meisten React-Projekte teilen:

- **`components/`**: wiederverwendbare Teile der Oberfläche. Ein Unterordner wie `components/ui/` enthält die kleinen Bausteine: Buttons, Eingabefelder, Dialoge.
- **`lib/`**: Hilfscode, der keine Oberfläche ist: Funktionen für Datumsangaben, Rollen und Berechtigungen, die Adresse des Backends und so weiter.
- **`modules/`** oder **`features/`**: größere Logikblöcke, nach Funktion gruppiert, zum Beispiel alles rund um Zahlungen oder Benachrichtigungen.

Wenn also ein Button überall falsch aussieht, schaue ich in `components/ui/`. Wenn eine Berechtigungsregel falsch ist, schaue ich in `lib/`. Wenn eine Funktion sich seltsam verhält, schaue ich in ihr Modul.

## Umgebungsvariablen

Eine letzte Sache hat mich anfangs verwirrt: Manche Werte stehen **nicht im Code**. Server-Adressen, geheime Schlüssel und ähnliche Einstellungen liegen in einer Datei namens `.env` auf jedem Computer und auf dem Server. Der Code liest sie nur über ihren Namen, etwa `process.env.SOMETHING`.

Warum? Weil derselbe Code an verschiedenen Orten läuft: auf meinem Laptop, auf einem Testserver und auf dem echten Produktionsserver, und jeder braucht andere Adressen und Geheimnisse. Und Geheimnisse dürfen **niemals** in Git landen, wo jeder mit Zugriff auf das Repository sie lesen könnte.

In Next.js wird eine Variable, deren Name mit `NEXT_PUBLIC_` beginnt, an den Browser geschickt. Sie darf also nie ein Geheimnis enthalten.

## Was ich mir merke

- Ein Produkt besteht aus mehreren Apps. Zuerst lernen, **welches Frontend mit welchem Backend spricht**.
- Das Frontend fragt, das Backend antwortet, und nur das Backend greift auf die Datenbank zu.
- Statuscodes zeigen, wo man suchen muss: **4xx** liegt meist an der Anfrage, **5xx** am Server.
- `localhost` ist mein eigener Computer, und jede laufende App braucht ihren eigenen **Port**.
- In Next.js sind **Ordner URLs**, und `page.tsx` macht einen Ordner zur Seite. `[Eckige Klammern]` sind dynamisch, `(runde Klammern)` sind unsichtbar.
- Geheimnisse gehören in `.env`, niemals in Git.

Der beste Rat, den ich in diesen ersten Tagen bekommen habe: Versuch nicht, alles zu verstehen. Versteh die Landkarte und zoom dann nur dort hinein, wo deine Aufgabe liegt.
