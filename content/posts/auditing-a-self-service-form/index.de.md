---
title: "Ein Self-Service-Formular prüfen, indem man einen echten Datensatz einträgt"
date: 2026-12-07
description: "Wie ich ein mehrstufiges Eingabeformular bewerte, bevor externe Nutzer sich darauf verlassen: einen echten Datensatz aus einer offiziellen Quelle eintragen, jede Hürde in einem festen Format dokumentieren, nach Schweregrad ordnen, die Ursachen in kleinen Commits beheben und jede Korrektur genauso prüfen."
tags: ["UX", "Formulare", "Testen", "prisma", "next.js"]
---

## Das Ziel

Ein Formular, das nur das eigene Team benutzt, darf Ecken und Kanten haben: Das Team kennt die Umwege. Ein **Self-Service**-Formular ist etwas anderes. Wenn externe Nutzer, etwa Partnerorganisationen, ihre eigenen Daten eintragen, wird jede unklare Beschriftung, jeder irreführende Standardwert und jeder stille Fehler entweder zu einem Support-Ticket oder, schlimmer, zu falschen Daten, die niemand bemerkt.

Die Aufgabe betraf ein mehrstufiges Formular, mit dem Institutionen ihre Studienangebote auf einer Plattform veröffentlichen. Das Ziel stand in einem Satz: *Institutionen sollen ihre Studienangebote selbst anlegen können.* Bevor ich irgendetwas verbesserte, musste ich wissen, was dem tatsächlich im Weg steht.

## Methode: ein echter Datensatz, vollständig eingetragen

Der zuverlässigste Weg, den ich kenne, um ein Formular zu bewerten, ist, es **wirklich zu benutzen**: einen echten Datensatz wählen, die Daten aus einem offiziellen Quelldokument nehmen und alles vollständig eintragen, durch jeden Schritt, so wie es die Zielgruppe tun würde.

Warum ein echter Datensatz und keine Testdaten?

- **Testdaten sind auf das Formular zugeschnitten.** Man tippt „Test 1“ und „100“ in die vorhandenen Felder, und das Formular wirkt in Ordnung. Echte Daten fragen nicht, welche Felder es gibt.
- **Echte Daten bringen echte Sonderfälle mit.** In meinem Fall wurde das Angebot über eine Universität vergeben, fand aber auf dem Campus einer Partneruniversität in einer anderen Stadt statt. Das Formular konnte das nicht abbilden: Der Ort eines Angebots kam immer von seiner Universität. Kein Testeintrag hätte das gezeigt.
- **Die Quelle zeigt, was fehlt.** Wenn das offizielle Dokument nichts über Gebühren sagt, was soll das Formular speichern? Diese Frage hat einen Datenfehler aufgedeckt, der unten beschrieben ist.

Zwei Regeln dabei:

1. **Denselben Einstieg wie die Zielgruppe nutzen.** Mit dem echten „Hinzufügen“-Button beginnen, nicht mit einer bekannten URL. Probleme in der Navigation sind ebenfalls Befunde.
2. **Die Notiz im Moment der Hürde schreiben.** Fünf Minuten später hat man sich angepasst und vergessen, dass man verwirrt war.

## Ein festes Format für jeden Befund

Unstrukturierte Notizen („der Dokumententeil ist unübersichtlich“) lassen sich schwer umsetzen. Ich schreibe jeden Befund in denselben fünf Teilen:

| Teil | Beantwortete Frage |
| --- | --- |
| **Wo** | Welche Seite, welcher Schritt, welches Feld? |
| **Was ist passiert** | Was habe ich getan, und was hat das Formular getan? Nur Fakten. |
| **Warum es wichtig ist** | Was geht für den Nutzer oder für die Daten schief? |
| **Vorschlag** | Eine konkrete Verbesserung. |
| **Schweregrad** | 🔴 Blocker, 🟠 Schwer oder 🟢 Leicht |

Der Schweregrad folgt einfachen Regeln:

- **Blocker**: Der Nutzer kann nicht abschließen, oder das Produkt zeigt einen Fehler.
- **Schwer**: Der Nutzer kann abschließen, macht aber wahrscheinlich einen Fehler oder speichert falsche Daten.
- **Leicht**: Reibung oder Inkonsistenz, ohne falsches Ergebnis.

Ein Beispiel:

> **Wo:** Schritt 2, Bewerbungsfristen.
> **Was ist passiert:** Ein zweiter Starttermin wurde erneut als *Wintersemester* angelegt, also habe ich unbemerkt zwei Wintertermine gespeichert.
> **Warum es wichtig ist:** Falsche Semester bedeuten falsche Fristen für Bewerber.
> **Vorschlag:** Den zweiten Termin standardmäßig auf das andere Semester setzen; warnen, wenn zwei Termine dasselbe Semester haben.
> **Schweregrad:** 🟠 Schwer

## Was die Prüfung ergeben hat

Ein einziges Angebot, eingetragen aus einem einzigen Quelldokument, ergab **16 Befunde: 1 Blocker, 9 schwere und 6 leichte**. Sie folgten einigen Mustern, nach denen ich heute in jedem Formular suche.

### 1. Client-Zustand, der vom Server abweicht

Ein Klick auf **Weiter** im ersten Schritt eines neuen Angebots zeigte *„An unexpected error occurred.“* Das Back-End-Log erklärte, warum: Eine **Unique-Constraint** war verletzt.

Beim Anlegen eines Angebots fügt der Server zusätzlich eine Reihe von Standard-Anzeigeeinstellungen ein. Die Seite hielt jedoch noch die leere Liste, die sie *vor* dem Anlegen geladen hatte, versuchte also dieselben Einstellungen erneut anzulegen, und die Datenbank lehnte die Duplikate ab. Das Angebot war gespeichert; dem Nutzer wurde das Gegenteil gesagt, und er hätte es wahrscheinlich ein zweites Mal angelegt.

**Lehre:** Wann immer der Server Daten als Nebeneffekt anlegt, muss der Client sie neu laden, oder der Schreibvorgang muss **idempotent** sein: Ihn zweimal zu senden, ergibt dasselbe wie einmal.

### 2. „Unbekannt“ still als Wert gespeichert

Das Quelldokument nannte keine Gebühr, also ließ ich das Feld leer. Nach dem Speichern zeigte es **0.00**. Das Formular für neue Angebote startete mit der Gebühr `0` statt mit „nicht erfasst“, aus *unbekannt* wurde also *kostenlos*, und Bewerbern wäre angezeigt worden, dass das Angebot nichts kostet.

**Lehre:** Ein leeres Feld und der Wert null bedeuten Verschiedenes. Für „nicht bekannt“ `null` speichern und nur eine Zahl speichern, die jemand tatsächlich eingegeben hat.

### 3. Standardwerte, die Fehler erzeugen

Das Beispiel mit dem zweiten Starttermin oben. Ein Standardwert ist eine Entscheidung, die der Nutzer nicht getroffen hat. Er sollte die wahrscheinlich richtige Antwort sein, nicht einfach der erste Eintrag einer Liste.

### 4. Texte, die dem Bildschirm widersprechen

Beim Anlegen eines Angebots stand in der Fußzeile, dass *„Save changes“* alles speichert. Auf diesem Bildschirm gab es keinen solchen Button.

### 5. Abhängigkeiten, die zu spät auffallen

Akzeptierte Sprachzertifikate werden einmal pro Universität festgelegt, nicht pro Angebot. Eine neue Universität hat noch keine, also zeigte der Schritt im Angebot ein leeres Feld, ohne Hinweis, wo man sie hinzufügt. Der Nutzer erfährt davon erst mitten im Formular.

### 6. Zu viele Optionen

Die Auswahl der Dokumenttypen hatte **86 Optionen**, unsortiert und mit Beinahe-Duplikaten. Das häufigste Dokument war nur unter einem unerwarteten Namen zu finden.

### 7. Keine Prüfung vor dem Veröffentlichen

**Veröffentlichen** war ab dem ersten Schritt verfügbar, und der letzte Schritt bot keine Zusammenfassung der eingegebenen Daten.

## Beheben: Ursachen statt Symptome, in zwei Durchgängen

Ich habe die Befunde in zwei Durchgängen behoben, jeweils in kleinen Commits mit eigenen Tests. Jede Korrektur musste vorher eine Prüfung bestehen: **Dient sie dem formulierten Ziel?**

### Erster Durchgang: was blockiert oder in die Irre führt

**Der Absturz** wurde zu einem Upsert auf dem eindeutigen Schlüssel der Einstellung: Die Zeile wird aktualisiert, wenn sie existiert, sonst angelegt. Der Client kann dieselben Einstellungen jetzt beliebig oft senden.

```ts
return prisma.sectionSetting.upsert({
  where: { programId_key_locale: { programId, key, locale } },
  update: values,
  create: { programId, key, locale, ...values },
});
```

Ein Unit-Test ruft den Endpunkt für einen bereits vorhandenen Schlüssel auf und prüft, dass aktualisiert statt abgebrochen wird.

**Die Gebühr** wird jetzt nur gespeichert, wenn tatsächlich eine erfasst wurde:

```ts
tuitionCents: form.feeRecorded ? form.tuitionCents : null,
```

**Der Standard-Starttermin** wählt jetzt das Semester, das noch nicht abgedeckt ist:

```ts
const used = new Set(intakes.map((i) => i.term));
const term = used.has("WINTER") && !used.has("SUMMER") ? "SUMMER" : "WINTER";
```

**Der Text** passt jetzt zum Bildschirm: Beim Anlegen sagt die Fußzeile, dass „Weiter“ das Angebot als Entwurf anlegt; beim Bearbeiten beschreibt sie die Buttons, die wirklich da sind.

### Zweiter Durchgang: alles andere

Die übrigen Befunde brauchten größere Änderungen, deshalb bekam jeder einen eigenen Commit:

- **Eigene Orte pro Angebot.** Ein Angebot kann jetzt angeben, wo der Unterricht stattfindet, getrennt von seiner Universität. Orte können geteilt sein, deshalb ändert das Speichern nie einen Ort, den etwas anderes nutzt, sondern legt einen neuen an. Listen und Suchkarten zeigen die Stadt des Unterrichts, sonst die der Universität.
- **Ein abschließender Schritt „Prüfen & veröffentlichen“.** Eine Checkliste mit Pflicht- und empfohlenen Angaben, jeweils mit Link zum Beheben, und eine Zusammenfassung jedes Schritts mit „Bearbeiten“-Buttons. **Veröffentlichen** gibt es nur dort.
- **Eine durchsuchbare Dokumentauswahl.** Tippen zum Filtern, häufige Dokumente zuerst, Duplikate ausgeblendet, Schnellauswahl für die üblichen Dokumente.
- **Starttermine als Karten** mit vollständigen Beschriftungen und einer Warnung, wenn zwei Termine dasselbe Semester haben.
- **Feste Listen statt Freitext** für Sprachen und Länder, damit „German“ und „Deutsch“ nicht mehr als zwei Sprachen gespeichert werden.
- **Zertifikate direkt im Formular.** Institutionen können die akzeptierten Zertifikate jetzt im Schritt des Angebots hinzufügen. Dafür brauchte der Server eine neue Zugriffsprüfung: Eine Institution darf nur Daten einer Universität ändern, deren Inhaber oder Bearbeiter sie ist.
- **Ungespeicherte Änderungen** werden angezeigt, mit einer Warnung vor dem Verlassen der Seite.

### Die Prüfung fand einen Fehler in meiner eigenen Korrektur

Ich habe jede Änderung über die echte Oberfläche geprüft, mit demselben Entwicklungs-Datensatz wie bei der Prüfung. Das hat sich gelohnt. Damit Listen die Stadt des Unterrichts zeigen, habe ich das Feld geändert, aus dem Listen den Ort lesen. Der Editor las aber die Adresse der **Universität** aus demselben Feld, und ein vollständiges Speichern schreibt diese Adresse zurück zur Universität. Das Speichern des Angebots hätte die ganze Universität still in die Stadt des Partnercampus verlegt.

Überschrieben wurde nichts, weil ich die gespeicherten Daten nach dem ersten Speichern geprüft habe. Die Korrektur: Der Editor liest die Adresse der Universität jetzt von der Universität, nicht aus einem Feld für die Anzeige.

**Lehre:** Ein Feld, das zum Anzeigen gedacht ist, darf nicht die Quelle zum Schreiben sein. Wer ändert, was ein Anzeigefeld bedeutet, muss jede Stelle suchen, die es zurückschreibt.

Dieselbe Prüfung fand drei kleinere Probleme: eine Anfrage für ein Angebot, das noch nicht existierte, eine Meldung „Ungespeicherte Änderungen“, die ein Suchfeld auslöste, und eine falsche Brotkrumen-Navigation. Jedes wurde eine eigene Korrektur.

## Ergebnisse

| | Anzahl |
| --- | --- |
| Befunde aus einem echten Datensatz | **16** (1 Blocker, 9 schwere, 6 leichte) |
| Behoben | **alle 16**, dazu ein unabhängiger Back-End-Fehler, der unterwegs auffiel |
| Probleme, die beim Prüfen der Korrekturen auffielen | 4, alle vor dem Review behoben |
| Pull Requests | 5, über Front-End und Back-End, ein Commit pro Korrektur |
| Tests | neue Unit-Tests für jede Back-End-Änderung und für die neue Listenzuordnung |

Jede Korrektur habe ich so geprüft wie die Prüfung selbst: über die echte Oberfläche, mit einem Entwicklungs-Datensatz. Die Entwicklungsdatenbank wurde mit dem Team geteilt, also habe ich nur angelegt, was die Aufgabe brauchte, und alles wieder entfernt, was nur zum Testen diente, etwa ein Test-Zertifikat.

## Checkliste

- Ein Formular prüfen, indem man **einen echten Datensatz** aus einer offiziellen Quelle vollständig einträgt, so wie die Zielgruppe.
- Am **echten Einstiegspunkt** beginnen und jede Notiz **im Moment der Hürde** schreiben.
- Ein **festes Format** nutzen: wo, was ist passiert, warum es wichtig ist, Vorschlag, Schweregrad.
- Nach den Mustern suchen: **abweichender Zustand**, **„unbekannt“ als Wert gespeichert**, **schlechte Standardwerte**, **widersprüchliche Texte**, **späte Abhängigkeiten**, **zu viele Optionen**, **kein Prüfschritt**.
- Schreibvorgänge mit Nebeneffekten **idempotent** machen; für „unbekannt“ **`null`** speichern, nicht `0`.
- Zuerst beheben, was die Zielgruppe blockiert oder in die Irre führt, **ein Anliegen pro Commit**, und jede Korrektur am Ziel messen.
- **Korrekturen wie die Prüfung selbst testen**, über die echte Oberfläche, und nach dem Speichern die gespeicherten Daten prüfen: Ein Anzeigefeld darf nie die Quelle für einen Schreibvorgang sein.
