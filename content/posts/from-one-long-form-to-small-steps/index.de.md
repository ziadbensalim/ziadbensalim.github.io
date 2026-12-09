---
title: "Vom langen Formular zu kleinen Schritten: Speichern bei jedem „Weiter“"
date: 2026-12-09
description: "Ein langes Bearbeitungsformular wird zu einem Schritt-für-Schritt-Editor, der jeden kleinen Teil bei „Weiter“ speichert: ein vorhandenes Muster wiederverwenden, nur Geändertes senden, festlegen, wann ein neuer Datensatz entsteht, und ein Test, der einen versteckten Schreibzugriff auf gemeinsame Daten aufdeckte."
tags: ["UX", "Formulare", "react", "next.js", "Testen"]
---

## Ausgangslage

Nach der [Prüfung des Formulars](/de/posts/auditing-a-self-service-form/), mit dem Institutionen ihre Studienangebote veröffentlichen, und den [Korrekturen danach](/de/posts/after-the-audit-search-catalogue-fixes/) funktionierte das Formular korrekt. Die Arbeit damit war aber anstrengend. Es hatte vier Reiter, jeder eine lange Seite voller Felder, und oben einen einzigen Knopf **Änderungen speichern**. Wer ihn vergaß, verlor seine Arbeit.

Die Anforderung des Reviewers war kurz:

- Anlegen und Bearbeiten sollen sich natürlicher anfühlen, mit **mehr Schritten und ohne lange Formulare**
- **jeder Klick auf „Weiter“ soll die Datenbank aktualisieren**
- es soll aussehen und funktionieren wie der **Profil-Editor**, der das bereits gut machte

## 1. Erst das Muster wiederverwenden, dann neu bauen

Der Profil-Editor hatte schon alles, was gefragt war:

- eine Übersicht der Abschnitte mit Fortschritt und Häkchen
- jeweils ein Abschnitt, mit einer Seitenliste seiner Teile
- unten die Knöpfe „Zurück“ und „Weiter“
- auf dem Handy ein Menü statt der Seitenliste

Dieser Code steckte in der Profilseite. Mein erster Pull Request änderte deshalb **überhaupt kein Verhalten**. Er verschob diese Teile nur in gemeinsame Komponenten, und die Profilseite nutzte sie von da an. Ich prüfte, dass das Profil genau so aussah und funktionierte wie vorher, und erst dann begann ich mit dem Editor für Studienangebote.

**Lehre:** Lautet die Anforderung „mach es wie diese Seite“, dann mache zuerst die Teile dieser Seite wiederverwendbar, in einer eigenen Änderung, die nichts Sichtbares ändert. Die zweite Änderung muss sie dann nur noch nutzen, und beide Seiten bleiben von selbst gleich.

## 2. Lange Abschnitte in kleine Teile zerlegen

Jeder der vier Abschnitte wurde zu ein paar kurzen Ansichten:

| Abschnitt | Teile |
| --- | --- |
| Grunddaten | Basisdaten · Unterrichtsort · Sprachen · Dauer & Gebühren · Kursdetails · Premium-Eintrag |
| Zulassung | Auf einen Blick · Voraussetzungen · Fristen & Starttermine · Bewerbungsunterlagen |
| Öffentliche Seite | Website & Bilder · Broschüre · Kontakte · Seiteninhalt |
| Prüfen & veröffentlichen | eine Checkliste und eine Zusammenfassung, mit einem Link zum genauen Teil für jede Lücke |

Beim Bearbeiten eines vorhandenen Angebots öffnet sich zuerst die Übersicht. Ein neues Angebot beginnt direkt bei den Basisdaten.

Zwei Details waren wichtiger als gedacht:

- **Ausgeblendete Teile bleiben eingebunden.** Manche Teile enthalten eigene Editoren mit ungespeichertem Zustand, etwa die Liste der Starttermine. Sie werden ausgeblendet, nicht entfernt, sodass beim Wechseln nichts verloren geht.
- **Die Position steht in der Adresse** (`?step=admissions&subsection=deadlines`). Neu laden oder ein geteilter Link öffnet denselben Teil. Ich nutzte `history.replaceState` statt neuer Verlaufseinträge. So verlässt der Zurück-Knopf des Browsers weiterhin den Editor, statt durch jeden Teil zu springen.

## 3. Bei „Weiter“ speichern, aber nur das Geänderte

„Bei jedem Weiter speichern“ klingt einfach. Das ganze Angebot bei jedem Klick zu speichern, würde aber jedes Mal alles senden. Außerdem könnte es ein Feld überschreiben, das jemand anderes inzwischen geändert hat. Stattdessen speichert jeder Teil **nur seine eigenen Felder**, und nur, wenn sie sich geändert haben.

Der Server behielt bereits jedes Feld, das in der Anfrage fehlt. Ein Teil kann also eine kleine Nutzlast senden:

```ts
function partPayload(part: string) {
  switch (part) {
    case "languages":
      return { general: { languages, required_german_level, required_english_level } };
    case "contacts":
      return { general: { contacts } };
    // … ein Fall pro Teil
  }
}
```

Um zu erkennen, ob sich ein Teil geändert hat, merkt sich der Editor dessen Nutzlast als JSON, wenn der Teil zum ersten Mal geöffnet wird. Bei „Weiter“ vergleicht er sie:

```ts
const snapshot = JSON.stringify(partPayload(activePart));
if (snapshot === savedSnapshots[activePart] && !hasRelatedChanges(activePart)) {
  return true; // nichts geändert: keine Anfrage, einfach weiter
}
```

Verknüpfte Datensätze wie Starttermine, Bewerbungszeiträume und Unterlagen hatten bereits ihre eigene Vergleichslogik. Ich teilte sie nach Teilen auf, sodass „Fristen“ nur Starttermine schreibt und „Unterlagen“ nur Unterlagen.

Dann sorgte ich dafür, dass **jeder Weg aus einem Teil** über dasselbe Speichern läuft:

- „Weiter“ und „Zurück“
- die Seitenliste und das Handy-Menü
- der Zurück-Pfeil in der Kopfzeile

Ist der Teil ungültig, etwa mit leerem Namen, wird der Wechsel blockiert und der Fehler angezeigt. Solange ungespeicherte Änderungen bestehen, fragt der Browser vor dem Neuladen oder Schließen des Tabs nach. Eine Änderung, die getippt und wieder rückgängig gemacht wird, zählt nicht als Änderung.

**Lehre:** „Bei Weiter speichern“ heißt eigentlich: „Nie eine Änderung verlieren und nie mehr senden als die Änderung.“ Suche jeden Weg, auf dem man eine Ansicht verlassen kann, nicht nur den Knopf, nach dem gefragt wurde.

## 4. Wann soll ein neuer Datensatz entstehen?

Ein neues Angebot kann nicht Teil für Teil gespeichert werden, bevor es existiert. Zum Anlegen braucht der Server einen Namen, eine Hochschule und eine Unterrichtssprache. Daher gilt:

- Innerhalb der Grunddaten, bis einschließlich **Sprachen**, prüft „Weiter“ nur den offenen Teil. Zwischen diesen Teilen kann man frei wechseln.
- **Nach den Sprachen** legt „Weiter“ das Angebot als **Entwurf** an. Die Adresse wechselt von `/programs/new` zur eigenen Bearbeitungsseite des Angebots.
- Von da an speichert jedes „Weiter“ den offenen Teil.

Der Hinweis über dem Formular sagt genau das, damit man weiß, wann der Entwurf entsteht.

## 5. Der Test, der Daten änderte, die er nicht ändern sollte

Um den ganzen Ablauf zu testen, legte ich ein klar benanntes Testangebot an. Ich füllte jeden Teil mit je einem „Weiter“, prüfte nach dem Neuladen alles und löschte es danach.

Beim Beobachten der Anfragen sah ich, dass der Teil „Website & Bilder“ `images: []` sendete. Ich sah im Servercode nach, wohin das geht. Das Feld **Bilder** im Formular wird nicht beim Angebot gespeichert. Der Server schreibt es in die **Hochschule** des Angebots, deren Fotos alle ihre Angebote teilen. Das Formular eines neuen Angebots beginnt mit einer leeren Liste. **Ein neues Angebot leerte also die Kartenfotos seiner Hochschule.** Bei der Hochschule, mit der ich testete, war das gerade passiert.

Ich prüfte das mit einer reinen Leseabfrage in der Datenbank. Dabei zeigte sich auch, dass das alte Formular dasselbe Problem hatte: Es sendete die Bilder bei jedem Anlegen. Ich tat drei Dinge:

1. **Die Fotos wiederhergestellt.** Die ursprünglichen Bildadressen standen noch in meinen früheren Arbeitsnotizen, und die Bilddateien lagen noch auf dem Server. Die Wiederherstellung prüfte ich in der Datenbank.
2. **Das Formular korrigiert.** Es sendet `images` jetzt nur, wenn die Bilder im Feld geändert wurden. Ein neues Angebot kann die Fotos seiner Hochschule nicht mehr leeren.
3. **Die Serverseite gemeldet**, an den Verantwortlichen, im Pull Request. Das Speichern eines Angebots sollte gemeinsame Hochschuldaten gar nicht ändern können. Diese Korrektur gehört ins Backend, als eigene Änderung.

**Lehre:** Wo ein Feld im Formular steht, sagt nichts darüber, wo es gespeichert wird. Schreibt ein End-to-End-Test in gemeinsame Daten, lies auch die **verknüpften** Datensätze zurück, nicht nur den bearbeiteten.

## 6. Eine letzte Prüfung, wie sie der Reviewer machen würde

Vor der Übergabe ging ich die Anforderung Punkt für Punkt durch, als wäre ich der Reviewer, mit einem Anfragen-Logger im Browser:

- alle **14 Teile** mit „Weiter“ durchlaufen und mit „Zurück“ zurück: **0 Anfragen**, wenn nichts geändert war
- ein leerer Name blockiert „Weiter“, die Seitenliste und den Zurück-Pfeil, und nichts wird gesendet
- `/programs/new` beginnt immer bei den Basisdaten und legt nichts an, bevor die nötigen Angaben da sind
- Neuladen, geteilte Links, das Handy-Menü und beide Fußzeilen-Knöpfe auf einem schmalen Bildschirm
- der Profil-Editor funktioniert mit den gemeinsamen Komponenten wie zuvor
- Typprüfung, Lint, Unit-Tests und ein **Produktions-Build**

Dabei fand ich zwei weitere Punkte und korrigierte beide:

- **Der Zurück-Pfeil** verließ den Editor, ohne zu speichern.
- **Die „Bearbeiten“-Knöpfe der Prüfung** öffneten einen Abschnitt bei seinem letzten Teil statt beim ersten.

**Lehre:** Teste gegen die ursprüngliche Anforderung, nicht gegen deine eigene Liste der Änderungen. Der Reviewer probiert die Wege aus, an die du nicht gedacht hast.

## Ergebnisse

| | |
| --- | --- |
| Lange Reiter ersetzt | 4 → 14 kurze Teile mit Übersicht, Seitenliste und Handy-Menü |
| Speichern | jeder Teil bei „Weiter“, nur geänderte Felder, über jeden Ausgang |
| Anfragen ohne Änderung | 0 |
| Gemeinsamer Code | Profil- und Angebots-Editor nutzen dieselben Schritt-Komponenten |
| Durch Testen gefundener versteckter Fehler | Speichern eines Angebots konnte die gemeinsamen Fotos der Hochschule löschen: wiederhergestellt, im Formular korrigiert, Backend gemeldet |
| Prüfung | End-to-End-Test mit einem Entwurf, der danach gelöscht wurde, ein vollständiger Durchlauf mit Anfragen-Logger und ein Produktions-Build |

## Checkliste

- „Mach es wie diese Seite“: **zuerst die Teile dieser Seite herauslösen**, in einer Änderung ohne sichtbaren Unterschied.
- Lange Formulare in **kleine Teile** zerlegen und ausgeblendete Teile **eingebunden lassen**, damit ihr ungespeicherter Zustand erhalten bleibt.
- **Nur den offenen Teil** speichern, und nur, wenn seine Nutzlast **von einem Snapshot abweicht**.
- **Jeder Ausgang** speichert oder blockiert: Weiter, Zurück, Seitenliste, Menü und Zurück-Pfeil. Vor dem Neuladen warnen.
- Einen neuen Datensatz **zum frühestmöglichen Zeitpunkt** anlegen und sagen, wann das ist.
- Die **Position in der Adresse** mit `replaceState` festhalten.
- Nach einem End-to-End-Test auf gemeinsamen Daten **auch verknüpfte Datensätze zurücklesen**.
- Eine letzte Prüfung **gegen die ursprüngliche Anforderung** machen, wie es der Reviewer tun würde.
