---
title: "Lange Formulare, die Leute wirklich ausfüllen: 12 Regeln für Schritt-für-Schritt-Editoren"
date: 2026-12-09
lastmod: 2026-12-12
description: "Expertentipps, wie aus einem langen, anstrengenden Formular kleine Schritte werden, denen man vertraut: jeder Ausgang speichert, nur Änderungen werden gesendet, ein Häkchen ist ein Versprechen, niemand wartet auf den Server, und Fehler lassen sich leicht beheben."
tags: ["UX", "Formulare", "react", "next.js", "Web-Architektur"]
---

Lange Formulare sind die Stelle, an der gute Produkte ihre Nutzer verlieren. Eine Seite voller Felder, ein einziger **Speichern**-Knopf oben, und ein vergessener Klick bedeutet: eine Stunde Arbeit ist weg.

Vor Kurzem habe ich so ein Formular in einen Schritt-für-Schritt-Editor verwandelt. Darin veröffentlichen Hochschulen ihre Studienangebote: vier Reiter, jeder eine lange Seite voller Felder. Daraus wurden vierzehn kurze Teile, und jedes **Weiter** speichert. Unterwegs habe ich die Regeln gesammelt, auf die es wirklich ankommt. Hier sind sie, damit du dir die Fehler sparst, die ich auf die harte Tour finden musste.

## 1. Kleine Schritte schlagen eine lange Seite

Menschen denken immer an eine Sache gleichzeitig: *Wo findet der Unterricht statt?* *Was kostet es?* *Welche Unterlagen brauche ich?* Eine lange Seite mischt das alles, versteckt, wie weit man schon ist, und macht es leicht, das Speichern zu vergessen.

**Probier das:** Gruppiere die Felder nach der Frage, die der Nutzer gerade beantwortet, mit wenigen Feldern pro Teil. Gib ihm eine Übersicht mit Fortschritt, eine Seitenliste mit den Teilen des aktuellen Abschnitts und unten **Zurück** und **Weiter**. Auf dem Handy wird die Seitenliste zu einem Menü.

## 2. Erst die gute Ansicht wiederverwendbar machen, dann neu bauen

Wenn deine App schon eine Ansicht hat, die genau so funktioniert, wie du es willst, bau sie nicht von vorne. Bei mir hatte der Profil-Editor schon Schritte, Häkchen und eine Seitenliste.

Meine erste Änderung tat deshalb **nichts Sichtbares**: Sie verschob nur die Bausteine des Profil-Editors in gemeinsame Komponenten, und ich prüfte, dass das Profil genau so aussah und funktionierte wie vorher. Erst dann baute ich den neuen Editor darauf auf. Später kostete ein dritter Editor kaum noch Arbeit, weil die Bausteine schon da waren.

**Probier das:** Wenn jemand sagt „mach es wie diese Seite“, mach zuerst die Teile dieser Seite wiederverwendbar, in einer eigenen Änderung. Dann bleiben beide Ansichten von selbst gleich, statt per Kopieren und Einfügen.

## 3. Nie eine Eingabe verlieren: Jeder Ausgang muss speichern

„Speichern, wenn der Nutzer auf Weiter klickt“ klingt nach einem Knopf. Ist es aber nicht. Man verlässt eine Ansicht auf viele Arten: Weiter, Zurück, die Seitenliste, das Handy-Menü, der Zurück-Pfeil im Kopfbereich, Neuladen, Tab schließen.

Jeder dieser Wege muss entweder **speichern** oder **anhalten und sagen, warum** (zum Beispiel: „Das Studienangebot braucht einen Namen“). Den Zurück-Pfeil hatte ich zuerst vergessen, erst meine eigene Schlussprüfung hat ihn gefunden.

**Probier das:** Bevor du das Speichern schreibst, liste jeden Weg aus der Ansicht auf. Und warne vor dem Neuladen oder Schließen, solange es ungespeicherte Änderungen gibt.

## 4. Nur senden, was sich geändert hat

Bei jedem Klick den ganzen Datensatz zu speichern ist langsam und riskant: Du könntest ein Feld überschreiben, das ein Kollege vor einer Minute geändert hat. Stattdessen sendet jeder Teil **nur seine eigenen Felder**, und nur, wenn sie sich geändert haben.

Der Trick ist ein Schnappschuss: Wenn ein Teil geöffnet wird, merkst du dir seine Werte. Bei Weiter vergleichst du.

```ts
if (JSON.stringify(currentValues) === snapshot) return goNext(); // nichts geändert, nichts gesendet
```

Das Ergebnis: Wer alle vierzehn Teile durchgeht, ohne etwas zu ändern, löst **null** Anfragen aus. Und eine Eingabe, die man tippt und wieder rückgängig macht, zählt als keine Änderung, genau wie Nutzer es erwarten.

## 5. Versteckt ist nicht weg

Wenn der Nutzer zu einem anderen Teil wechselt, **versteck** den alten, statt ihn zu entfernen. Manche Teile enthalten eigene kleine Editoren, etwa eine halb ausgefüllte Liste von Terminen, und beim Entfernen ginge das verloren.

Halte außerdem die Position des Nutzers in der Adresse fest, etwa `?step=admissions&part=deadlines`. Neuladen oder ein geteilter Link öffnen dann denselben Teil. Aktualisiere sie mit `history.replaceState` statt mit neuen Verlaufseinträgen, damit der Zurück-Knopf des Browsers den Editor verlässt, statt durch vierzehn Teile zu springen.

## 6. Leg fest, wann der Datensatz entsteht, und sag es laut

Du kannst Teil fünf von etwas nicht speichern, das noch gar nicht existiert. Frag dich also: *Was braucht der Server mindestens, um es anzulegen?* Hier waren das ein Name, eine Hochschule und eine Unterrichtssprache.

Bis diese ausgefüllt sind, prüft Weiter nur den Teil. Weiter in dem Teil, der sie vervollständigt, legt das Studienangebot als **Entwurf** an, und ein kurzer Hinweis über dem Formular sagt genau das. Keine Überraschungen.

Dieselbe Frage bestimmte den zweiten Editor, für Hochschulen. Logo, Fotos und Adresse werden alle zur ID der Hochschule gespeichert. Deshalb fragt „Hochschule hinzufügen“ zuerst nur nach den Namen und der Website und öffnet danach den vollen Editor.

**Bonusregel:** Wenn Nutzer mitten im Ablauf etwas anlegen müssen (etwa weil die Hochschule in der Liste fehlt), gib ihnen einen Hin- und Rückweg. Speichere ihren Entwurf, lass sie das Fehlende anlegen und bring sie danach zurück, mit allem wiederhergestellt und dem neuen Eintrag schon ausgewählt.

## 7. Ein Häkchen ist ein Versprechen

Diese Regel ist mir am wichtigsten. Ein grünes Häkchen sagt dem Nutzer: *Dieser Teil ist gespeichert und fertig.* Erscheint es schon beim Tippen oder bleibt es nach einem fehlgeschlagenen Speichern stehen, dann lügt es. Und sobald ein Häkchen lügt, glaubt man keinem mehr.

Diese Regeln habe ich aufgeschrieben und auf alle drei Editoren angewendet:

- **Häkchen kommen nur aus gespeicherten Daten**, nie vom Tippen.
- **Optionale Teile** bekommen ein Häkchen, sobald dort Weiter gedrückt wurde und nichts Gespeichertes unvollständig ist.
- **Ein Abschnitt** bekommt erst ein Häkchen, wenn alle seine Teile eins haben.
- **Ein fehlgeschlagenes Speichern nimmt das Häkchen weg**, bis ein Speichern klappt.
- **Meldungen folgen den Daten.** „Ungespeicherte Änderungen“ verschwindet, wenn die Änderung rückgängig gemacht wird, ein Fehler verschwindet, wenn seine Ursache behoben ist, und keine alte Meldung folgt dem Nutzer in den nächsten Teil.

Wenn der Server zusätzlich ein „vollständig“-Kennzeichen speichert, berechne es aus **denselben** Regeln. Dann können Bildschirm und Server nie unterschiedlicher Meinung sein.

**Probier das:** Teste deine Versprechen genau in den Momenten, in denen sie brechen: nach dem Rückgängigmachen, nach einem Fehler, nach dem Neuladen.

## 8. Lass niemanden auf den Server warten

Eine langsame Verbindung darf das Formular nicht einfrieren. Der Trick: erst prüfen, später speichern.

1. **Prüf den Teil sofort im Browser**: Pflichtfelder, Datumsformate, ein Dokument ohne Typ.
2. **Wenn alles passt, öffne sofort den nächsten Teil** und speichere im Hintergrund. Oben steht „Wird gespeichert…“, dann „Gespeichert.“

Das nennt man *optimistisches* Speichern: Du sagst dem Nutzer „fertig“, bevor der Server antwortet. Das ist ein positives Versprechen, und drei Regeln halten es ehrlich:

- **Halte die Reihenfolge ein.** Speichervorgänge kommen in eine Warteschlange, damit ein späterer Teil nie vor einem früheren beim Server ankommt.
- **Mach Fehler laut und leicht behebbar.** Nimm das Häkchen weg, nenne den Teil („Kontakte konnten nicht gespeichert werden“) und biete einen Klick zurück an. Behalte die Eingaben im Formular, damit ein erneutes Weiter sie wieder sendet.
- **Warte nur, wo es wirklich zählt**: vor dem Veröffentlichen, vor dem Verlassen des Editors, vor dem Schließen des Tabs und beim Anlegen eines neuen Datensatzes (die nächsten Teile brauchen seine ID).

Ein Detail hat mich erwischt: Wenn ein Speichern fehlschlug, habe ich alles zurückgerollt, auch die Tatsache, dass der Nutzer Weiter gedrückt hatte. Der zweite Versuch speicherte dann zwar, aber das Häkchen kam nie zurück. Roll die **Daten** zurück, behalte die **Bestätigung**.

## 9. Wo ein Feld auf dem Bildschirm steht, sagt nichts darüber, wo es gespeichert wird

Das Feld **Bilder** stand ganz normal im Formular des Studienangebots. Der Server speicherte die Bilder aber bei der **Hochschule** des Angebots, deren Fotos sich alle ihre Studienangebote teilen. Ein neues Studienangebot schickte eine leere Bilderliste, und so **löschte das Anlegen eines Studienangebots die Fotos seiner Hochschule**.

Gefunden habe ich das nur, weil ich den ganzen Ablauf getestet und danach auch die zugehörigen Daten angeschaut habe, nicht nur das bearbeitete Angebot. Die Fotos wurden wiederhergestellt, das Formular sendet Bilder jetzt nur noch, wenn jemand sie wirklich geändert hat, und die Serverseite wurde dem Verantwortlichen gemeldet.

**Probier das:** Lies nach jedem Test, der Daten schreibt, auch die **zugehörigen** Datensätze zurück.

## 10. Erst messen, dann beschuldigen

Beim Testen meldete Weiter manchmal „Nicht gespeichert: unerwarteter Fehler“, aber das Dashboard der Datenbank war komplett grün. Bevor ich Code anfasste, habe ich jede Station gemessen:

- eine einfache Netzwerkverbindung zum Datenbank-Host: etwa 0,1 Sekunden
- eine echte Datenbankverbindung über den Pooler: 1 bis 15 Sekunden
- die Geduld des Datenbank-Clients: 5 Sekunden

Code und Datenbank waren also in Ordnung. Der Netzwerkweg war langsam, und Anfragen, die abbrachen, kamen nie an. Deshalb hatte das Dashboard nichts zu melden. Das Backend wartet jetzt länger auf die Verbindung, hält sie am Leben und versucht es beim Start erneut.

**Probier das:** Ein grünes Dashboard beweist nur, dass die Anfragen in Ordnung waren, die *angekommen* sind. Miss zuerst den Weg.

## 11. Fehler testen, ohne echte Daten zu beschädigen

Wie testest du „der Server ist langsam“ oder „das Speichern schlägt fehl“ auf einer gemeinsamen Datenbank? Gar nicht an der Datenbank. Du täuschst das Netzwerk an seinem Rand vor: In einem eigenen Browser-Tab umhüllst du `fetch`, sodass Schreibanfragen nach einer gewählten Verzögerung mit Erfolg oder Fehler antworten.

So kannst du langsames Speichern, fehlgeschlagenes Speichern und schnelle Doppelklicks testen, wann immer du willst, ohne jedes Risiko. Danach bestätigt eine reine Leseabfrage, dass sich kein echter Datensatz geändert hat.

## 12. Mach die letzte Runde wie der Reviewer

Teste gegen die **ursprüngliche Anforderung**, nicht gegen deine eigene Liste der Änderungen. Geh jeden Teil durch, drück jeden Knopf, probier einen schmalen Bildschirm, lade neu, öffne einen geteilten Link. Der Reviewer probiert die Wege, an die du nicht gedacht hast, also probier sie vorher. Meine letzte Runde fand noch zwei Fehler, darunter den Zurück-Pfeil aus Regel 3.

## Die Kurzfassung

- Kleine Teile, eine Übersicht, sichtbarer Fortschritt.
- Die gute Ansicht wiederverwendbar machen, bevor du eine neue baust.
- Jeder Ausgang speichert oder hält mit einer Begründung an.
- Nur Änderungen senden. Nichts geändert, nichts gesendet.
- Teile verstecken statt entfernen, und die Position in der URL halten.
- Wissen, wann der Datensatz entsteht, und es dem Nutzer sagen.
- **Ein Häkchen ist ein Versprechen**: nur aus gespeicherten Daten, weg, wenn das Speichern scheitert.
- Erst prüfen, dann weitergehen, im Hintergrund speichern, in der richtigen Reihenfolge.
- Nach einem Test auch die zugehörigen Daten zurücklesen.
- Den Weg messen, bevor du den Code beschuldigst.
- Das Netzwerk vortäuschen, um Fehler zu testen.
- Mit einer Runde als Reviewer abschließen.
