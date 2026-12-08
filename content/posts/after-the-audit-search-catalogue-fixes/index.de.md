---
title: "Nach der Prüfung: Ein Filter, der nur eine Seite kannte, und weitere Korrekturen im Katalog"
date: 2026-12-08
description: "Folgearbeit an einem Studienkatalog: Beschriftungen, die aus „unbekannt“ eine Behauptung machten, zwei Adressen für ein Formular, ein Suchfilter, dessen Optionen nur von der aktuellen Seite kamen, und ein Hochschulprofil, vervollständigt aus offiziellen Quellen."
tags: ["Suche", "Paginierung", "Datenqualität", "nestjs", "next.js"]
---

## Ausgangslage

Nach der [Prüfung des Formulars](/de/posts/auditing-a-self-service-form/), mit dem Institutionen ihre Studienangebote veröffentlichen, habe ich ein echtes Angebot darüber veröffentlicht. Als ich es so suchte, wie es Besucher tun, zeigten sich vier weitere Probleme. Keines war ein Absturz, und jedes zeigte Besuchern etwas, das nicht stimmte.

## 1. Beschriftungen, die aus „unbekannt“ eine Behauptung machen

Seit der Prüfung speichert das Gebührenfeld „nicht erfasst“ als `null` statt als `0`. Die Suchkarten zeigten aber weiterhin **„Kostenlos“** für jedes Angebot ohne Gebühr. Genauso zeigte eine Karte **„Privat“**, wenn niemand angegeben hatte, ob die Hochschule öffentlich oder privat ist.

Die Korrektur war an beiden Stellen dieselbe: Ein Wert mit drei Zuständen braucht drei Beschriftungen.

| Gespeicherter Wert | Beschriftung |
| --- | --- |
| eine Zahl | die Gebühr |
| `0` | Kostenlos |
| `null` | Nicht erfasst |

Bei öffentlich oder privat zeigt `true` „Öffentlich“, `false` „Privat“ und `null` gar nichts. Außerdem habe ich dem Hochschul-Editor das fehlende Feld „Öffentlich oder privat“ hinzugefügt, damit man `null` bewusst setzen, ändern und leeren kann.

**Lehre:** Wer „unbekannt“ ehrlich speichert, muss den Wert bis zu jeder Stelle verfolgen, an der er angezeigt wird.

## 2. Ein Formular, eine Adresse

Administratoren und Institutionen nutzten dasselbe Formular für Studienangebote unter zwei Adressen, eine pro Rolle. Links, Hilfetexte und Lesezeichen waren auf beide verteilt, und beide Seiten mussten von Hand gleich gehalten werden.

Ich habe das Formular unter eine einzige Adresse gelegt, die die Rolle selbst prüft, und dauerhafte Weiterleitungen von den alten Adressen eingerichtet, damit kein bestehender Link und kein Lesezeichen kaputtgeht. Jeder Button zeigt jetzt auf die neue Adresse.

**Lehre:** Die Rolle entscheidet, was jemand tun darf, nicht welche URL er kennen muss.

## 3. Ein Filter, der nur die aktuelle Seite kannte

Die Suche hat einen Filter **Stadt / Institution** mit Suchfeld. Ein Besucher meldete: Wer eine Stadt eintippte, die eindeutig Angebote hatte, sah *„Keine Hochschulen oder Städte gefunden“*, aber nur auf der zweiten Ergebnisseite.

### Die Ursache

Der Filter baute seine Optionen aus den Angeboten, die **bereits im Browser geladen** waren. Ergebnisse kommen seitenweise, also kannte der Filter auf Seite 2 nur die Städte und Hochschulen von Seite 2. Alles andere im Katalog existierte für den Filter nicht.

Eine zweite Lücke stammte aus der früheren Arbeit: Ein Angebot kann jetzt in einer anderen Stadt unterrichtet werden als seine Hochschule. Die Suche selbst fand bereits **beide** Städte, die Optionen enthielten aber nicht beide.

### Die Korrektur

Die Optionen kommen jetzt vom Server, für den **ganzen Katalog**, mit denselben Filtern wie die Suche selbst:

```ts
// Suche und Optionen nutzen denselben Baustein für die where-Bedingung,
// damit der Filter nie eine Option anbietet, die die Suche nicht findet.
async searchLocationOptions(options: ProgramSearchFilterOptions) {
  const where = await this.buildSearchWhere(options);
  const rows = await this.prisma.programs.findMany({ where, select: { /* Stadtfelder */ } });
  // Stadt der Hochschule UND Stadt des Unterrichts hinzufügen,
  // Duplikate entfernen, alphabetisch sortieren
}
```

- Zuerst habe ich die bestehende Filterlogik in eine eigene Funktion, `buildSearchWhere`, verschoben, und die Suche ruft sie auf. So stimmen Suche und Optionen immer überein.
- Ein neuer Endpunkt liefert alle passenden Hochschulen und Städte, mit beiden Städten für jedes Angebot.
- Das Front-End lädt die vollständige Liste einmal und führt sie mit dem bereits Geladenen zusammen. Schlägt die Anfrage fehl, funktioniert der Filter wie vorher.
- Eine Hochschule ist über ihren Anzeigenamen und über ihren offiziellen Namen auffindbar.

Beide Seiten haben Unit-Tests: Das Back-End liefert beide Städte und jede Hochschule, und das Front-End führt die Listen richtig zusammen und entfernt Duplikate.

### Prüfung

Ich habe genau den gemeldeten Fall geprüft: Seite 2, Name der Stadt eintippen. Hochschule und Stadt erscheinen jetzt beide, und die Auswahl zeigt jeweils das Angebot.

**Lehre:** Wenn Daten seitenweise kommen, ist alles, was aus „dem Geladenen“ gebaut wird, nur eine Stichprobe. Filter, Zählungen und Optionslisten brauchen die vollständige Menge vom Server.

## 4. Ein Profil aus offiziellen Quellen vervollständigen

Die Hochschule, die ich vorher angelegt hatte, zeigte kein Logo, keine Fotos und keine Adresse, während die anderen Hochschulen all das hatten. Ich habe sie Feld für Feld mit drei vollständigen Datensätzen verglichen und jede Lücke aufgelistet. Dann habe ich jeden Wert von den **offiziellen Seiten** der Hochschule genommen:

- die Straßenadresse
- das Gründungsjahr
- die Seite für internationale Bewerber
- die akzeptierten Deutschzertifikate und ihre Mindestniveaus
- welche Stellen Kopien beglaubigen dürfen, aus dem eigenen Merkblatt der Hochschule
- den offiziellen Kontakt für Bewerber

Die vollständige Liste habe ich dem Reviewer vorgelegt, bevor ich etwas änderte, und sie erst nach der Freigabe eingetragen.

Unterwegs gab es zwei Dinge zu lernen.

**Die Plattform zeigt nur Bilder von freigegebenen Hosts.** Das Front-End nutzt eine Bildkomponente, die Bilder nur von einer kurzen Liste von Hosts lädt. Ein Link zu einem frei lizenzierten Foto auf einem anderen Host hätte die Karte kaputt gemacht. Deshalb liefen Logo und Fotos über den plattformeigenen Upload, der sie auf einem freigegebenen Host speichert. Ich habe frei lizenzierte Bilder verwendet.

**Ich habe einen eigenen früheren Fehler korrigiert.** Ein früheres Speichern hatte den Kontakt des Angebots als Kontakt der Hochschule abgelegt. Das vervollständigte Profil ersetzt ihn durch den echten Kontakt der Hochschule, und ich habe die gespeicherten Daten danach geprüft.

Der Admin-Editor deckt die meisten Felder ab. Einige, etwa die Fotos auf den Karten, haben dort kein Feld. Dafür habe ich ein kurzes Skript geschrieben, das nur diesen einen Datensatz ändert, und die Änderung wurde mit Freigabe des Verantwortlichen ausgeführt.

**Lehre:** Um einen Datensatz zu vervollständigen, mit guten Datensätzen vergleichen, um die Lücken zu finden, jeden Wert aus einer offiziellen Quelle nehmen und nach dem Speichern die gespeicherten Daten zurücklesen.

## Ergebnisse

| | |
| --- | --- |
| Probleme, gefunden beim Suchen nach einem echten Datensatz | 4 |
| Pull Requests | 5 (Front-End und Back-End), ein Anliegen pro Commit |
| Tests | neue Unit-Tests für den Filter im Back-End und im Front-End |
| Profil aus offiziellen Quellen vervollständigt | jedes fehlende Feld, dazu Logo und zwei Fotos |
| Prüfung | jede Korrektur über die echte Oberfläche geprüft, auch genau der gemeldete Fall |

## Checkliste

- Nach dem Veröffentlichen echter Daten **so danach suchen wie ein Besucher**: suchen, filtern, öffnen.
- Einem Wert mit drei Zuständen **drei Beschriftungen** geben; „unbekannt“ ist weder „kostenlos“ noch „privat“.
- **Eine Adresse pro Aufgabe**; die Rolle auf der Seite prüfen und alte Adressen weiterleiten.
- Filteroptionen nie aus der **aktuellen Ergebnisseite** bauen, sondern vom Server holen, mit **denselben Filtern** wie die Suche.
- Suche und Optionen nutzen **einen gemeinsamen Baustein** für die where-Bedingung.
- Datensätze **im Vergleich mit guten** vervollständigen, Werte aus **offiziellen Quellen** nehmen, Freigabe einholen, dann **die gespeicherten Daten zurücklesen**.
- Prüfen, welche **Bild-Hosts** das Front-End erlaubt, bevor man ein Bild verlinkt.
