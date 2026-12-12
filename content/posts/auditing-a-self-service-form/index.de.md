---
title: "Finde die Fehler in einem Formular, bevor deine Nutzer es tun"
date: 2026-12-07
lastmod: 2026-12-12
description: "Expertentipps für die Prüfung eines Formulars: mit einem echten Datensatz testen, jeden Befund gleich aufschreiben, nach sieben typischen Fallen suchen (von „leer wurde null“ bis „keine Prüfung vor dem Veröffentlichen“) und Korrekturen genauso prüfen, wie man die Probleme gefunden hat."
tags: ["UX", "Formulare", "Testen", "Datenqualität"]
---

Ein Formular, das nur dein eigenes Team benutzt, darf ein paar Ecken und Kanten haben, denn das Team kennt die Umwege. Ein Formular, das Fremde ganz allein ausfüllen, darf das nicht. Jede unklare Beschriftung wird zu einem Support-Ticket, oder schlimmer: zu falschen Daten, die niemand bemerkt.

Ich habe ein Formular geprüft, in dem Institutionen ihre Studienangebote selbst veröffentlichen. Ein einziges echtes Studienangebot, von Anfang bis Ende eingetragen, brachte **16 Befunde**. Hier ist meine Methode, und hier sind die Fallen, nach denen ich seitdem in jedem Formular suche.

## 1. Teste mit einem echten Datensatz, nicht mit Testdaten

Testdaten passen sich dem Formular an. Du tippst „Test 1“ und „100“ in die Felder, die es gibt, und alles sieht gut aus. Echten Daten ist egal, welche Felder es gibt.

Mein echtes Studienangebot gehörte zu einer Hochschule, wurde aber auf dem Campus einer Partnerhochschule in einer anderen Stadt unterrichtet. Das Formular konnte das nicht ausdrücken: Die Stadt eines Studienangebots kam immer von seiner Hochschule. Kein ausgedachter Eintrag hätte das je gezeigt.

**Probier das:** Nimm einen echten Datensatz, hol seine Daten aus einer offiziellen Quelle (eine Broschüre, eine Webseite) und trag **alles** ein, durch jeden Schritt, so wie der echte Nutzer es tun würde.

## 2. Komm durch die Vordertür

Fang dort an, wo der echte Nutzer anfängt: beim echten **Hinzufügen**-Knopf, nicht bei einer URL, die du zufällig kennst. Wenn das Formular schwer zu finden ist, ist das dein erster Befund.

## 3. Schreib die Notiz in dem Moment, in dem du verwirrt bist

Fünf Minuten später hast du dich schon angepasst und vergessen, dass du je festhingst. Genau dieser Moment der Verwirrung sind die wertvollsten Daten, die du bekommst. Halte ihn sofort fest.

## 4. Schreib jeden Befund gleich auf

„Der Teil mit den Unterlagen ist chaotisch“ kann niemand umsetzen. Ich schreibe jeden Befund in denselben fünf Teilen auf:

| Teil | Beantwortet die Frage |
| --- | --- |
| **Wo** | Welche Ansicht, welcher Schritt, welches Feld? |
| **Was passiert ist** | Was habe ich getan, und was hat das Formular getan? Nur Fakten. |
| **Warum es wichtig ist** | Was geht für den Nutzer oder die Daten schief? |
| **Vorschlag** | Eine konkrete Verbesserung. |
| **Schweregrad** | Blocker, Schwer oder Leicht |

Die Regeln für den Schweregrad sind einfach:

- **Blocker**: Der Nutzer kommt nicht ans Ziel oder sieht einen Fehler.
- **Schwer**: Der Nutzer kommt ans Ziel, speichert aber wahrscheinlich etwas Falsches.
- **Leicht**: lästig, aber am Ende ist nichts falsch.

Hier ein echtes Beispiel:

> **Wo:** Schritt 2, Bewerbungsfristen.
> **Was passiert ist:** Ein zweiter Starttermin wurde wieder als *Winter*semester angelegt, und ich speicherte zwei Wintertermine, ohne es zu merken.
> **Warum es wichtig ist:** Bewerber würden falsche Fristen sehen.
> **Vorschlag:** Den zweiten Termin auf das andere Semester setzen und warnen, wenn zwei Termine dasselbe Semester haben.
> **Schweregrad:** Schwer

Mit demselben Format lassen sich Befunde leicht sortieren, besprechen und in der richtigen Reihenfolge beheben.

## 5. Die sieben Fallen, nach denen du in jedem Formular suchen solltest

Meine 16 Befunde ließen sich in sieben Muster einteilen. Nach diesen suche ich jetzt in jedem Formular.

### Falle 1: Bildschirm und Server sind sich nicht einig

Ein Klick auf **Weiter** zeigte *„Ein unerwarteter Fehler ist aufgetreten.“* Das Studienangebot war aber gespeichert. Was passiert war: Beim Anlegen erzeugte der Server im Hintergrund auch einige Standardeinstellungen. Die Seite hielt noch ihre alte, leere Liste, versuchte dieselben Einstellungen noch einmal anzulegen, und die Datenbank lehnte die Duplikate ab. Der Nutzer sieht also einen Fehler für etwas, das geklappt hat, und legt es wahrscheinlich ein zweites Mal an.

**Regel:** Wenn der Server selbst Daten anlegt, muss die Seite sie neu laden, oder das Speichern muss gefahrlos doppelt gesendet werden können. Ein üblicher Weg ist ein *Upsert*: die Zeile aktualisieren, wenn es sie gibt, sonst anlegen.

### Falle 2: Leer wurde heimlich zu null

Die Quelle nannte keine Gebühr, also ließ ich das Feld leer. Nach dem Speichern stand dort **0,00**. Die Seite hätte Bewerbern erzählt, das Studium sei kostenlos, obwohl es in Wahrheit niemand wusste.

**Regel:** „Unbekannt“ und „null“ sind verschiedene Antworten. Speichere *nichts* (`null`), wenn niemand einen Wert eingetragen hat, und speichere nur eine Zahl, die wirklich jemand getippt hat.

### Falle 3: Ein Standardwert, den niemand gewählt hat

Das Beispiel mit dem zweiten Starttermin oben. Ein Standardwert ist eine Entscheidung, die der Nutzer nicht getroffen hat. Mach ihn deshalb zur **wahrscheinlichsten richtigen Antwort**, nicht einfach zum ersten Eintrag der Liste.

### Falle 4: Text, der nicht zum Bildschirm passt

Unten stand *„Änderungen speichern sichert alles“*. Auf dieser Ansicht gab es aber gar keinen Knopf „Änderungen speichern“. Hilfetexte müssen beschreiben, was wirklich da ist.

### Falle 5: Etwas wird von woanders gebraucht, und man merkt es erst mittendrin

Anerkannte Sprachzertifikate wurden pro Hochschule eingerichtet, an einer ganz anderen Stelle. Eine neue Hochschule hatte keine, also zeigte der Schritt ein leeres Feld, ohne Hinweis, wo man sie hinzufügt.

**Regel:** Wenn ein Schritt von etwas abhängt, das woanders eingerichtet wird, sag das früh, und noch besser: Lass den Nutzer es direkt dort hinzufügen.

### Falle 6: Zu viele Auswahlmöglichkeiten

Die Liste der Dokumenttypen hatte **86 Einträge**, unsortiert, mit fast gleichen Doppelungen. Das häufigste Dokument versteckte sich unter einem unerwarteten Namen.

**Regel:** Lange Listen brauchen eine Suche beim Tippen, die häufigen Einträge zuerst und keine Duplikate. Schnellknöpfe für die üblichen paar helfen noch mehr.

### Falle 7: Veröffentlichen ohne Prüfung

**Veröffentlichen** war schon ab dem allerersten Schritt möglich, und am Ende gab es keine Zusammenfassung.

**Regel:** Beende das Formular mit einem Prüfschritt: eine Checkliste mit allem, was fehlt, jeweils mit einem „Beheben“-Link, und eine Zusammenfassung aller Schritte mit „Bearbeiten“-Knöpfen. Zeig Veröffentlichen nur dort.

## 6. Behebe in der richtigen Reihenfolge

Zuerst behebst du, was **blockiert oder in die Irre führt**: den Absturz, das falsche „kostenlos“, den schlechten Standardwert, den falschen Text. Dann den Rest. Eine Korrektur pro Änderung, jede mit eigenem Test, und jede gemessen am Ziel der ganzen Aufgabe: *Können Institutionen ihre Studienangebote selbst eintragen?*

Manche Korrekturen waren klein (der Upsert, `null` für eine unbekannte Gebühr). Andere waren echte Funktionen: ein Prüfschritt, eine durchsuchbare Dokumentauswahl, ein eigener Unterrichtsort pro Studienangebot und Zertifikate direkt im Formular. Am Ende waren alle 16 behoben.

## 7. Prüf deine Korrekturen genauso, wie du die Probleme gefunden hast

Ich habe jede Korrektur über die echte Oberfläche geprüft, mit derselben Art von Datensatz wie bei der Prüfung. Das fand einen Fehler in **meiner eigenen Korrektur**.

Damit Listen den Unterrichtsort zeigen, hatte ich geändert, was ein Anzeigefeld enthält. Der Editor las aber auch die Adresse der **Hochschule** aus genau diesem Feld, und das Speichern des Studienangebots schrieb sie zurück zur Hochschule. Ein einziges Speichern hätte still und leise die ganze Hochschule in die Stadt des Partners verlegt. Ich habe es bemerkt, weil ich mir nach dem ersten Speichern die gespeicherten Daten angesehen habe, bevor etwas überschrieben war.

**Regel:** Ein Feld, das zum **Anzeigen** gedacht ist, darf nie die Quelle zum **Speichern** sein. Wenn du änderst, was ein Anzeigefeld bedeutet, such jede Stelle, die es zurückschreibt.

Dieselbe Prüfung fand noch drei kleinere Probleme, die jeweils eine eigene Korrektur bekamen.

## 8. Sei ein guter Gast bei gemeinsamen Daten

Die Entwicklungsdatenbank teilte sich das ganze Team. Deshalb habe ich nur angelegt, was die Aufgabe brauchte, und alles wieder entfernt, was ich nur zum Testen hinzugefügt hatte.

## Die Kurzfassung

- Prüfe ein Formular mit **einem echten Datensatz** aus einer offiziellen Quelle, von Anfang bis Ende.
- Komm durch den **echten Einstieg** und schreib Notizen **in dem Moment**, in dem du verwirrt bist.
- Ein Format für jeden Befund: wo, was passiert ist, warum es wichtig ist, Vorschlag, Schweregrad.
- Such nach den sieben Fallen: **Bildschirm gegen Server**, **leer wurde null**, **schlechte Standardwerte**, **falscher Text**, **späte Abhängigkeiten**, **zu viel Auswahl**, **keine Prüfung vor dem Veröffentlichen**.
- Erst beheben, was blockiert oder in die Irre führt, eine Korrektur pro Änderung.
- Korrekturen über die echte Oberfläche prüfen und **die gespeicherten Daten zurücklesen**. Anzeigefelder speisen nie ein Speichern.
- Bei gemeinsamen Daten nur anlegen, was du brauchst, und danach aufräumen.
