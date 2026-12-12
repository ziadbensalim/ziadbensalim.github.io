---
title: "Lass deine Bildschirme nicht lügen: 6 Lehren aus Suchergebnissen und Listen"
date: 2026-12-08
lastmod: 2026-12-12
description: "Expertentipps, wie man Daten ehrlich zeigt: die eigenen Daten suchen wie ein Besucher, drei Zuständen drei Beschriftungen geben, eine Adresse pro Aufgabe, Filter aus dem ganzen Katalog bauen, Datensätze aus offiziellen Quellen vervollständigen und prüfen, woher Bilder kommen dürfen."
tags: ["Suche", "Datenqualität", "UX", "Web-Architektur"]
---

Ein Formular zu reparieren ist nur die halbe Arbeit. Die andere Hälfte ist jede Stelle, an der diese Daten wieder auftauchen: Suchergebnisse, Karten, Filter, Profilseiten.

Nachdem ich [ein Formular repariert hatte](/de/posts/auditing-a-self-service-form/), in dem Institutionen ihre Studienangebote veröffentlichen, habe ich ein echtes Studienangebot veröffentlicht und es dann gesucht wie ein Besucher. Nichts ist abgestürzt. Aber vier Ansichten zeigten Dinge, die nicht stimmten. Jede davon hat mir eine Regel beigebracht, die sich zu merken lohnt.

## 1. Such deine Daten so, wie ein Besucher es tun würde

Hör nicht bei „wurde gespeichert“ auf. Such danach. Filter danach. Öffne die Karte. Öffne die Seite. Genau dort versteckten sich alle vier Probleme, und keins davon wäre im Formular selbst je aufgefallen.

## 2. Drei Antworten brauchen drei Beschriftungen

Im Formular hatte ich „wir kennen die Gebühr nicht“ schon ehrlich gemacht: Es wurde als *nichts* (`null`) gespeichert statt als `0`. Die Suchkarten machten aus „nichts“ aber immer noch **„Kostenlos“**. Und eine Hochschule, bei der niemand eingetragen hatte, ob sie staatlich oder privat ist, erschien als **„Privat“**.

Ein Wert, der *ja*, *nein* oder *unbekannt* sein kann, braucht für jeden Fall eine Beschriftung:

| Gespeicherter Wert | Was die Karte zeigt |
| --- | --- |
| eine Zahl | die Gebühr |
| `0` | Kostenlos |
| nichts (`null`) | Nicht angegeben |

Bei staatlich oder privat: Ja zeigt „Staatlich“, Nein zeigt „Privat“, und unbekannt zeigt gar nichts. Außerdem habe ich das fehlende Feld im Hochschul-Editor ergänzt, damit man den Wert bewusst setzen, ändern und löschen kann.

**Regel:** Wenn du deine gespeicherten Daten ehrlich über „unbekannt“ machst, verfolge diesen Wert bis zu **jeder** Ansicht, die ihn zeigt. Eine vergessene Karte reicht, um Besuchern etwas Falsches zu erzählen.

## 3. Eine Aufgabe, eine Adresse

Admins und Institutionen bearbeiteten Studienangebote mit demselben Formular, aber unter zwei verschiedenen Adressen, eine pro Rolle. Dadurch war alles doppelt: Links, Hilfetexte und Lesezeichen, dazu zwei Seiten, die man von Hand gleich halten musste.

Ich habe das Formular auf **eine Adresse** verlegt, die die Rolle des Nutzers selbst prüft, und dauerhafte Weiterleitungen von den alten Adressen eingerichtet. So bricht kein bestehender Link und kein Lesezeichen.

**Regel:** Die Rolle sollte entscheiden, was jemand *darf*, nicht, welche URL er kennen muss. Das ist eine gute Gewohnheit für jede App mit mehreren Arten von Nutzern.

## 4. Ein Filter muss den ganzen Katalog kennen, nicht nur die aktuelle Seite

Diesen Fehler hat ein Besucher gemeldet: Wer eine Stadt eintippte, in der es eindeutig Studienangebote gab, bekam *„Keine Hochschulen oder Städte gefunden“*, aber nur auf Seite 2 der Ergebnisse.

Die Ursache: Der Filter baute seine Auswahl aus den Ergebnissen, die **schon im Browser geladen** waren. Ergebnisse kommen seitenweise, also kannte der Filter auf Seite 2 nur die Städte von Seite 2. Alles andere im Katalog existierte für ihn schlicht nicht.

Es gab noch eine zweite Lücke. Ein Studienangebot kann jetzt in einer anderen Stadt unterrichtet werden als seine Hochschule. Die Suche selbst fand schon beide Städte, der Filter bot aber nur eine an.

Die Lösung: Die Auswahl kommt jetzt vom Server, für den **ganzen** Katalog, gebaut vom **selben Code**, der auch die Suche baut. So kann der Filter nie etwas anbieten, das die Suche nicht findet, und nichts übersehen, das sie findet. Wenn das Laden der Auswahl fehlschlägt, funktioniert der Filter weiter wie früher.

**Regel:** Wenn Daten seitenweise kommen, ist alles, was aus „dem Geladenen“ gebaut wird, aus einer **Stichprobe** gebaut. Summen, Zählungen und Filteroptionen brauchen das ganze Bild, also frag den Server.

**Architektur-Tipp:** Lass die Suche und ihre Filteroptionen eine einzige Funktion teilen, die die Auswahl des Nutzers in Datenbankbedingungen übersetzt. Zwei Kopien dieser Logik laufen früher oder später auseinander.

## 5. Vervollständige einen Datensatz im Vergleich mit guten

Die Hochschule, die ich vorher angelegt hatte, sah leer aus: kein Logo, keine Fotos, keine Adresse. Die anderen hatten das alles. Also habe ich sie Feld für Feld mit drei vollständigen Hochschulen verglichen und jede Lücke aufgeschrieben.

Dann habe ich jeden fehlenden Wert von den **offiziellen Seiten** der Hochschule geholt: Adresse, Gründungsjahr, die Seite für internationale Bewerber, anerkannte Sprachzertifikate, wer Unterlagen beglaubigen darf, und den richtigen Kontakt. Die vollständige Liste habe ich dem Reviewer gezeigt, **bevor** ich etwas geändert habe, und erst nach seiner Freigabe übernommen.

Unterwegs fand ich einen eigenen Fehler: Ein früheres Speichern hatte den Kontakt des Studienangebots als Kontakt der Hochschule eingetragen. Ich habe ihn behoben und es offen gesagt. Eigene Fehler offen zuzugeben gehört zum Job und schafft Vertrauen.

**Regel:** Um einen Datensatz zu vervollständigen, vergleiche ihn mit guten, um die Lücken zu finden, nimm jeden Wert aus einer offiziellen Quelle, hol dir eine Freigabe und lies die gespeicherten Daten danach zurück.

## 6. Prüf, woher Bilder kommen dürfen

Das Frontend zeigt nur Bilder von einer kurzen Liste erlaubter Hosts. Ein Link zu einem Foto irgendwo anders hätte eine kaputte Karte ergeben. Deshalb kamen Logo und Fotos über den plattformeigenen Upload, der sie auf einem erlaubten Host speichert. Und ich habe nur frei lizenzierte Bilder verwendet.

**Regel:** Bevor du irgendein Bild verlinkst, finde heraus, welche Bild-Hosts dein Frontend erlaubt.

## Die Kurzfassung

- Nach dem Veröffentlichen echter Daten **such sie wie ein Besucher**: suchen, filtern, öffnen.
- Ein Wert mit drei Zuständen braucht **drei Beschriftungen**. „Unbekannt“ ist nicht „kostenlos“ und nicht „privat“.
- **Eine Adresse pro Aufgabe.** Die Rolle entscheidet über Rechte, alte Adressen leiten weiter.
- Seitenweise Daten sind eine Stichprobe. **Filteroptionen kommen vom Server**, gebaut vom selben Code wie die Suche.
- Datensätze **im Vergleich mit guten** vervollständigen, aus **offiziellen Quellen**, mit Freigabe vorher.
- Die **erlaubten Bild-Hosts** prüfen, bevor du ein Bild verlinkst.
