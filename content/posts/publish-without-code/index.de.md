---
title: "Veröffentlichen ohne Code: 12 Prüfungen, bevor du einem Selbstbedienungs-Formular vertraust"
date: 2026-12-15
description: "Expertentipps, damit Nicht-Entwickler auf einer Live-Website veröffentlichen können: das ganze Leben eines Eintrags testen, niemanden in einem Schritt festhalten, Hinweise sichtbar lassen, falsche Eingaben bereinigen oder ablehnen, nie ewig warten, Beispieltext abfangen, beim Löschen fremde Daten schützen, jede Antwort melden, alte Kopien löschen und prüfen, was Suchmaschinen wirklich sehen."
tags: ["Formulare", "UX", "Testen", "SEO", "Web-Architektur"]
---

„Kann jemand ein neues Programm über die Website anlegen, veröffentlichen und in der Suche finden, ohne Entwickler?“ Das klingt nach einer Ja-oder-Nein-Frage. Ist es aber nicht. Das Formular kann perfekt funktionieren, und die ehrliche Antwort ist trotzdem Nein.

Hier sind die Prüfungen, die ich mache, bevor ich sage: „Ja, das kann jeder veröffentlichen.“ Die Beispiele stammen aus einem Studienkatalog: ein Programm über das Admin-Formular anlegen, veröffentlichen und wieder löschen.

## 1. Teste das ganze Leben eines Eintrags, nicht nur das Formular

Das Formular ist nur der erste Tag im Leben eines Eintrags. Danach wird er veröffentlicht, gefunden, geteilt, geändert und irgendwann gelöscht. Jeder dieser Schritte kann für sich kaputtgehen.

**Beispiel:** Anlegen und Veröffentlichen klappten. Erst beim Löschen des Testprogramms zeigten sich zwei echte Probleme: Das Löschen hätte alle Bewerbungen gelöscht, die Studierende für dieses Programm geschickt hatten, und die gelöschte Seite blieb online.

**Probier das:** Leg einen Testeintrag mit einem eindeutigen Namen an („TEST, nicht verwenden“) und nimm ihn den ganzen Weg mit: anlegen, veröffentlichen, suchen, öffentliche Seite öffnen, löschen, prüfen, dass er überall weg ist. Dann räum auf, was er hinterlassen hat.

## 2. Nur der „Weiter“-Knopf darf jemanden aufhalten

Prüfungen sind gut. Prüfungen, die die Tür abschließen, nicht. Wenn jeder Weg aus einem Schritt die Prüfung auslöst, sitzt man mit einem falschen Wert fest, bis man die Seite neu lädt und seine Arbeit verliert.

**Beispiel:** Ein gespeichertes Programm ohne Unterrichtssprache sperrte den Editor in diesem Schritt. Zurück, das Seitenmenü und der Zurück-Pfeil reagierten alle nicht mehr.

**Probier das:** Lass „Weiter“ prüfen und anhalten. Jeder andere Weg lässt dich gehen, nimmt dem Schritt sein Häkchen und hinterlässt eine sichtbare Markierung, die zurückführt.

## 3. Ein Hinweis, der verschwindet, ist kein Hinweis

Eine kurze Meldung (ein *Toast*) ist nach ein paar Sekunden weg. Wenn ein Problem nur dort steht, übersieht man es, und der Schritt bleibt still unfertig.

**Probier das:** Lass Probleme sichtbar, bis sie gelöst sind. Zwei Farben reichen: Gelb für „gespeichert, aber es fehlt noch etwas“, Rot für „nicht gespeichert“. Setz die Markierung an den Schritt, seinen Abschnitt und die Übersicht, und liste vor dem Veröffentlichen alles auf, was noch offen ist.

## 4. Bereinige, was du kannst, lehne ab, was du nicht kannst

Manche falsche Eingabe hat eine klare Bedeutung: `example.org` ist eine Website, `Meine Seite!` soll die Adresse `meine-seite` werden, und `1.10` ist der 1. Oktober. Andere Eingaben bedeuten gar nichts: `abc` als Bildadresse oder ein Kontakt mit nur einer Telefonnummer und ohne Namen.

**Probier das:** Korrigier die erste Sorte still und zeig das Ergebnis. Lehn die zweite Sorte mit einer Meldung ab, die sagt, wie man es richtig macht, zum Beispiel „Gib die vollständige Website-Adresse ein, zum Beispiel https://www.example.org.“

## 5. Nichts darf ewig warten

Wenn ein Server nie antwortet, steht „Wird gespeichert…“ für immer da. Niemand weiß, ob man warten, neu laden oder neu anfangen soll.

**Beispiel:** Ein langsames Speichern ließ sogar die ganze Seite einfrieren, als jemand auf den Schritt klickte, der noch gespeichert wurde.

**Probier das:** Gib jeder Anfrage ein Zeitlimit, das etwas länger ist als das des Servers, und sag dann, was passiert ist: „Der Server hat zu lange gebraucht.“ Und wenn ein Klick auf ein Speichern warten muss, dann einmal. Lass ihn sich nie immer wieder selbst aufrufen.

## 6. Beispieltext ist auch Inhalt

Editoren füllen neue Blöcke oft mit Beispieltext, damit das Layout stimmt: „Neues Thema“, „Füge eine Einleitung für diesen Abschnitt hinzu.“ Er soll ersetzt werden. Manchmal macht das niemand.

**Beispiel:** Zwei veröffentlichte Seiten zeigten echten Besuchern „Füge eine Einleitung für diesen Abschnitt hinzu.“

**Probier das:** Führ eine Liste aller Beispieltexte, die dein Editor erzeugt, und warne vor dem Veröffentlichen, wenn noch einer davon da ist.

## 7. Löschen darf keine fremden Daten mitnehmen

Eine Datenbank kann die „Kinder“ eines Eintrags automatisch mitlöschen (ein *Cascade*). Für die eigenen Details eines Programms ist das praktisch. Für Dinge, die anderen Menschen gehören, ist es gefährlich, zum Beispiel für die Bewerbungen von Studierenden.

**Probier das:** Frag bei jeder Tabelle, die auf die Tabelle zeigt, aus der du löschst: „Wem gehören diese Daten?“ Wenn sie jemand anderem gehören, lehn ab und sag warum: „Dieses Programm kann nicht gelöscht werden, weil es 2 Bewerbungen hat. Nimm es stattdessen offline.“ Lass auch die Datenbank ablehnen, damit eine vergessene Prüfung an anderer Stelle keinen Schaden anrichten kann. Und behalte die Geschichte: Markier alte Einträge als *archiviert*, statt sie zu löschen.

## 8. Jeder Knopf muss melden, was der Server gesagt hat

Ein Knopf, der die Seite „egal was passiert“ neu lädt, sieht auch dann erfolgreich aus, wenn es schiefging.

**Probier das:** Warte auf die Antwort. Zeig „Wird gelöscht…“ und sperr einen zweiten Klick. Bei einem Fehler zeig den Grund vom Server und lass die Seite, wie sie ist. Lade nur nach echtem Erfolg neu.

## 9. Veröffentlichen und Löschen müssen alte Kopien entfernen

Schnelle Websites behalten Kopien von Seiten (einen *Cache*): die Seite selbst, die Suchergebnisse, die Sitemap (die Seitenliste für Suchmaschinen). Wenn niemand sie leert, bleibt eine gelöschte Seite stundenlang online, und eine neue taucht vielleicht nicht in der Suche auf.

**Probier das:** Leere nach Veröffentlichen, Offline-Nehmen und Löschen jede Kopie, die den Eintrag zeigt. Prüf dann von außen: Seite, Suche und Sitemap öffnen.

## 10. Prüf, was Suchmaschinen wirklich sehen

Suchmaschinen lesen das HTML, das der Server schickt. Inhalt, der erst erscheint, wenn JavaScript im Browser läuft, kann übersehen werden.

**Probier das:** Ruf die Seite ohne Browser ab und such nach: Titel und Beschreibung, der Hauptüberschrift, dem echten Inhalt, strukturierten Daten (hier: eine Beschreibung des Kurses), einem Canonical-Link (der „offiziellen“ Adresse der Seite), Links zu den anderen Sprachversionen, einem Sitemap-Eintrag und robots-Regeln, die es erlauben. Prüf außerdem, dass eine fehlende Seite mit dem Status „nicht gefunden“ (404) antwortet, nicht mit „OK“ (200).

## 11. Jede Sprachversion muss bei ihrer eigenen Adresse bleiben

Eine übersetzte Seite sollte überall sagen: „Ich bin die deutsche Seite.“ Wenn ihr Canonical-Link `/de/seite` sagt, ihre Teilen-Adresse (`og:url`, die soziale Netzwerke lesen) aber `/seite`, sendest du widersprüchliche Signale.

**Probier das:** Vergleich auf einer Seite pro Sprache den Canonical-Link und `og:url`. Es muss dieselbe Adresse sein.

## 12. Eine öffentliche Seite macht Versprechen, also prüf auch die Worte

Die Daten können stimmen, während der Satz drumherum falsch ist.

**Beispiel:** Die Fristen galten nur für einige Bewerbergruppen, aber die Seite sagte: „Für alle Bewerber gelten dieselben Termine.“ Eine Gruppe hatte überhaupt keine Frist.

**Probier das:** Lies die öffentliche Seite so, als müsstest du danach handeln, und frag: „Für wen gilt dieser Satz?“ Wenn nicht für alle, nenn die Gruppen.

## Die Kurzfassung

- Nimm einen klar benannten Testeintrag mit durch Anlegen, Veröffentlichen, Finden, Teilen und Löschen. Dann aufräumen.
- Nur „Weiter“ darf aufhalten. Jeder andere Weg lässt gehen und hinterlässt eine Markierung.
- Lass Hinweise sichtbar, bis sie gelöst sind: Gelb für fehlend, Rot für nicht gespeichert.
- Bereinige eindeutige Eingaben. Lehn sinnlose Eingaben mit einer Anleitung ab.
- Gib jeder Anfrage ein Zeitlimit und sag, was passiert ist.
- Warne, bevor Beispieltext veröffentlicht wird.
- Lösch nie fremde Daten per Cascade mit. Ablehnen, erklären, archivieren.
- Knöpfe melden die Antwort des Servers. Kein stilles Neuladen.
- Leere Seiten-, Such- und Sitemap-Kopien nach Veröffentlichen und Löschen.
- Prüf das Server-HTML wie eine Suchmaschine, und lass fehlende Seiten 404 antworten.
- Canonical-Link und og:url müssen in jeder Sprache übereinstimmen.
- Lies die öffentlichen Sätze, nicht nur die Daten.
