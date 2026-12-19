---
title: "Partnerkonten: 16 Regeln, bevor Externe ihre eigene Ecke deiner Website verwalten"
date: 2026-12-19
description: "Expertentipps für eigene Konten externer Organisationen: Zugriff über IDs statt Namen verknüpfen, Rollen innerhalb jedes Partners vergeben, jede Angabe nur einmal speichern, jede geerbte Tür des normalen Kontos schließen, Entwürfe privat halten, den Server testen statt nur die Seiten, Einladungen auf jedem Weg hinein sicher behandeln und mit zwei Testpartnern auf echten Daten testen, ohne etwas kaputtzumachen."
tags: ["Berechtigungen", "Sicherheit", "Anmeldung", "Testen", "Web-Architektur"]
---

Das Ticket war ein Satz: *„Partner sollen nur ihre eigene Einrichtung verwalten können: ihre Seite bearbeiten und eigene Programme anlegen. Leg einen erfundenen Partner an und prüf, dass er nur kann, was er darf.“*

Klingt nach einer Funktion. In Wahrheit ist es ein Versprechen über **jede** Seite, jeden Knopf und jeden Server-Endpunkt der Website, auch über die, an die niemand gedacht hat, als die Partner dazukamen. Auf einer Studienplattform, auf der Hochschulen eigene Konten bekommen, habe ich dieses Versprechen von Anfang bis Ende geprüft und 20 Probleme gefunden. Hier sind die Regeln, die ich mitgenommen habe, damit du deine eigenen Partnerkonten prüfen kannst.

Ein paar Wörter, die ich benutze:

- Ein **Partner** ist eine externe Organisation (hier eine Hochschule) mit eigenem Login auf deiner Website.
- Der **Server** ist der Teil der Website, der Daten speichert und entscheidet, was erlaubt ist. Die **Seiten** (Formulare, Knöpfe) fragen nur den Server.
- Ein **Endpunkt** (englisch *route*) ist eine Adresse auf dem Server, die eine Aufgabe erledigt, zum Beispiel „dieses Programm speichern“ oder „diese Veranstaltung löschen“. Jeder Knopf ruft einen Endpunkt auf.

## Teil 1: Die Verbindung zwischen einem Partner und seinen Sachen gestalten

### 1. Verknüpf Zugriff über eine ID, nie über einen Namen

Namen ändern sich. Leute benennen um, korrigieren Tippfehler, übersetzen. Wenn „dieser Partner gehört zu jener Hochschule“ durch den Vergleich zweier Namen bestimmt wird, reißt die Verbindung an dem Tag, an dem jemand einen davon ändert.

**Beispiel:** Partner konnten ein Programm anlegen, es aber nie wiederfinden. Ihre Liste zeigte Programme, deren Hochschulname zum Organisationsnamen des Partners passte, und beide waren unterschiedlich geschrieben. Dazu hatten Hochschulen zwei Namen: einen offiziellen (oft auf Deutsch) und einen englischen Anzeigenamen. Nachdem ein Admin die Hochschule umbenannt hatte, schlug das Anlegen eines Programms ganz fehl.

**Probier das:** Gib jedem Eintrag eine feste Nummer, die sich nie ändert (eine **ID**), und speicher die Verbindung als eigene kleine Tabelle: Partner-ID, Hochschul-ID, Rolle. So eine Tabelle heißt **Mitgliedschaft** (englisch *membership*). Benenn dann im Test die Hochschule um und prüf, dass sich für den Partner nichts ändert.

### 2. Vergib Rollen innerhalb jedes Partners und teste jede davon

Eine Person an einer Hochschule pflegt vielleicht die Seite, eine andere soll nur schauen. Dafür gibt es **Rollen**. Hier waren es drei: **Owner** und **Editor** dürfen ändern, **Viewer** darf nur lesen.

Die sichere Gewohnheit heißt **minimale Rechte** (englisch *least privilege*): Jede Rolle bekommt nur, was sie braucht. Und die Prüfung gehört auf den Server, an eine Stelle: „Ist diese Person Owner oder Editor dieser Hochschule?“ Nicht: „Ist diese Person ein Partner?“

**Probier das:** Schreib bei jeder Aktion, die etwas ändert, auf, welche Rollen sie dürfen. Teste dann mit einem Viewer und stell sicher, dass jede Änderung abgelehnt wird. Wenn du keinen Viewer von Hand anlegen kannst, schreib einen automatischen Test, der die Regel festhält.

### 3. Eine Angabe, ein Ort

Eine Kopie einer Angabe (etwa ein Name, der beim Einladen des Partners gespeichert wurde) stimmt am Tag, an dem sie entsteht, und läuft danach davon.

**Beispiel:** Nachdem eine Hochschule umbenannt wurde, zeigte die Partnerliste der Admins weiter den alten Namen, weil sie eine beim Einladen gespeicherte Kopie zeigte. Die Suche nach dem neuen Namen fand den Partner nicht.

**Probier das:** Frag bei jedem angezeigten Wert: „Woher kommt der?“ Wenn es eine Kopie ist, lies stattdessen das Original (den aktuellen Namen der Hochschule, über die Mitgliedschaft). Wenn du die Kopie wirklich brauchst, aktualisier sie, sobald sich das Original ändert. Entwickler nennen das eine **einzige Quelle der Wahrheit** (englisch *single source of truth*).

### 4. Manche Felder gehören dir, nicht dem Partner

Ein Partner soll seine Seite bearbeiten, aber nicht alles darauf. Manche Felder sind deine Entscheidungen: der offizielle Name, die Kontoart, wer eingeladen werden darf.

**Probier das:** Markier jedes Feld mit „Partner darf ändern“ oder „nur wir ändern“. Sperr die zweite Sorte **auf dem Server**, mit einem klaren Grund: *„Nur wir können den offiziellen Namen ändern. Ändere stattdessen den Anzeigenamen.“* Zeig das Feld im Formular schreibgeschützt, damit niemand etwas eintippt, das dann abgelehnt wird.

Eine kleine Falle: Prüf Pflichtfelder **nachdem** du Leerzeichen am Anfang und Ende entfernt hast (das heißt **Trimmen**). Sonst zählt ein Name aus drei Leerzeichen als „ausgefüllt“, und du bekommst eine Hochschule mit leerem Namen.

## Teil 2: Jede Tür schließen

### 5. Eine neue Rolle erbt jede Tür der alten

Partnerkonten bauen meist auf dem normalen Benutzerkonto auf. Damit bekommen sie still alles, was ein normaler Benutzer kann, außer du schließt es.

**Beispiel:** Hochschulpartner konnten die Seiten für Studierende öffnen, eine Bewerbung für ein Programm starten und sogar bis zur Zahlungsseite für ein Studierenden-Abo kommen.

**Probier das:** Schreib auf, was ein normaler Benutzer alles kann, und entscheide Punkt für Punkt, ob ein Partner das darf. Schließ die „Nein“-Punkte zuerst auf dem Server, mit einer klaren Meldung (*„Partnerkonten können sich nicht auf Programme bewerben“*). Dann versteck sie in den Menüs. Stopp eine Zahlung, **bevor** der Zahlungsanbieter überhaupt kontaktiert wird, damit niemand für etwas zahlt, das er nicht nutzen kann.

### 6. Seiten brauchen auch ein Schloss, nicht nur die Daten

Selbst wenn der Server alles ablehnt, verwirrt eine Seite, die sich öffnet: eine leere Liste oder ein volles Formular, das beim Speichern scheitert.

**Beispiel:** Partner konnten die Admin-Seite „Partner hinzufügen“ öffnen. Der Server schickte die Liste nicht, also stand dort „Keine Partner passen zu deinen Filtern“, und der echte Grund blieb verborgen.

**Probier das:** Leg für jede Seite fest, wer sie öffnen darf, und schick alle anderen an einen sinnvollen Ort (ein Partner landet in seinem eigenen Arbeitsbereich). Prüf das auch in jeder Sprachversion der Adresse, etwa `/de/admin/...`.

### 7. Zeig keinen Knopf, den der Server ablehnt

Der umgekehrte Fehler verwirrt genauso: ein Knopf, der da ist, aber immer scheitert.

**Beispiel:** Die Programmliste der Partner nutzte die Tabelle der Admins mit und zeigte deshalb einen Löschen-Knopf. Löschen dürfen nur Admins, also endete jeder Klick mit einem Fehler.

**Probier das:** Prüf bei jedem Knopf, den ein Partner sieht, ob der Server Ja sagen würde. Wenn nie, zeig ihn nicht. Und andersherum: Einen Knopf zu verstecken ist Komfort, keine Sicherheit. Der Server muss trotzdem ablehnen.

### 8. Entwürfe sind privat, bis sie veröffentlicht sind

„Nicht veröffentlicht“ muss heißen, dass niemand von außen ihn lesen kann, nicht nur, dass er nicht im Menü steht.

**Beispiel:** Ein Programmentwurf war nirgends verlinkt, aber Programme sind fortlaufend nummeriert (2745, 2746, 2747 …). Wer die nächste Nummer ausprobierte, konnte den Entwurf über den Server lesen.

**Probier das:** Leg einen Entwurf an, meld dich ab und öffne ihn über seine Adresse und über den Server. Mach dasselbe angemeldet als ein anderer Partner. Beide sollten **404 „nicht gefunden“** bekommen, nicht 403 „verboten“: „Verboten“ verrät einem Fremden schon, dass unter dieser Adresse etwas existiert.

## Teil 3: Den Server testen, nicht nur die Seiten

### 9. Greif jeden Endpunkt mit dem Login des Partners an

Ein versteckter Knopf schützt nichts. Jeder kann die Anfrage kopieren, die der Knopf schicken würde, und sie selbst schicken, mit einer anderen Nummer darin. Die echte Regel lebt auf dem Server, also testest du sie dort.

**Beispiel:** Ich habe jeden Endpunkt aufgelistet, den ein Partner missbrauchen könnte (etwa 140), und jeden angemeldet als Partner aufgerufen, nur mit Testdaten. Keiner ließ den Partner etwas ändern, das ihm nicht gehörte.

**Probier das:** Frag bei jedem Endpunkt, der etwas liest oder ändert: „Was, wenn ein Partner ihn mit der ID **von jemand anderem** aufruft?“ Die Antworten, die du siehst, sind Zahlen namens **Statuscodes**:

- **401**: „Wer bist du?“ Nicht angemeldet.
- **403**: „Ich kenne dich, und nein.“ Die Antwort, die du willst.
- **404**: „Hier ist nichts.“ Auch gut, besonders bei Entwürfen.
- **400**: „Deine Anfrage ist falsch ausgefüllt.“ **Kein** Beweis für irgendetwas (siehe nächste Regel).
- **200 / 201**: „Erledigt.“ Wenn du das bei fremden Daten siehst, hast du ein Loch gefunden.

### 10. Ein 400 ist kein 403: Prüf die Reihenfolge im Code

Ein Server prüft oft zuerst das Formular („Ist jedes Feld richtig ausgefüllt?“) und **dann** die Berechtigung. Eine schludrige Testanfrage bekommt also 400, und du erfährst nicht, ob eine richtige durchkäme.

**Probier das:** Wenn du ein 400 bekommst, schick entweder eine richtig ausgefüllte Anfrage (nur mit Testdaten), oder lies den Code und prüf, dass die Berechtigung geprüft wird, **bevor irgendetwas gespeichert wird**. „Als Erstes prüft diese Funktion, ob du Admin bist“ ist der Satz, nach dem du suchst.

### 11. Berechtigungen frisch lesen, nicht in den Login einbacken

Nach der Anmeldung behält der Browser ein **Token**: eine unterschriebene Notiz vom Server, die sagt „das ist Benutzer 66“, gültig für ein paar Stunden. Wenn im Token auch steht „und ihm gehört Hochschule 29“, behält ein entfernter Partner diese Macht, bis das Token abläuft.

**Beispiel:** Das Token hier gilt zwei Stunden. Jede Partnerprüfung liest die Mitgliedschaft bei jeder Anfrage aus der Datenbank, also verlor ein gelöschter Partner sofort den Zugriff.

**Probier das:** Speicher „wer du bist“ im Token und schlag „was du darfst“ bei jeder Anfrage in der Datenbank nach. Teste es dann: Entfern einen Partner, während er angemeldet ist, und prüf, dass sein nächster Klick abgelehnt wird.

## Teil 4: Einladungen

### 12. Entscheide, was passiert, wenn die eingeladene E-Mail schon ein Konto hat

Partner registrieren sich meist nicht selbst. Du lädst sie ein: Die Website legt ein Konto **ohne Passwort** an und schickt per E-Mail einen einmaligen Link, um eins festzulegen. Aber was, wenn sich `staff@uni.example` letztes Jahr schon als normaler Benutzer registriert hat? Konto weiterverwenden? Löschen? Ablehnen?

Jede Wahl hat ihren Preis. Weiterverwenden mischt die Bewerbungen eines Studierenden in ein Partnerkonto. Löschen kann die Daten oder ein bezahltes Abo von jemandem vernichten.

**Probier das:** Schreib die Regeln auf, bevor du programmierst, und stimm sie mit der Person ab, der das Produkt gehört. Meine waren:

- Das alte Konto nur löschen, wenn es nie richtig benutzt wurde.
- Wenn es echte Daten hat, dem Admin genau zeigen, was verloren geht, und um Bestätigung bitten.
- Wenn es für etwas zahlt oder ein Admin ist, ablehnen.
- Ist die E-Mail schon ein Partner oder schon eingeladen, ablehnen und auf „Einladung erneut senden“ verweisen.

### 13. Jeder Weg hinein muss Einladungen kennen

Zur Erinnerung: Eine eingeladene Person hat ein Konto ohne Passwort, bis sie den Link öffnet. Jeder Weg ins Konto muss das bemerken.

**Beispiel:** Ein eingeladener Partner, der **„Mit Google fortfahren“** statt des E-Mail-Links anklickte, wurde als normaler Studierender angemeldet. Die Einladung wurde komplett übersprungen. Bei der Anmeldung mit Google (einem **Social Login**) bestätigt Google „diese Person besitzt diese E-Mail“, und die Website verknüpft Google dann mit dem Konto dieser E-Mail. Niemand hatte diesem Code von Einladungen erzählt. Auch die Registrierung mit derselben E-Mail gab den falschen Rat: „melde dich stattdessen an“, an jemanden ohne Passwort.

**Probier das:** Schreib jeden Weg ins Konto auf: Registrierung, Anmeldung mit Passwort, jedes Social Login, Passwort zurücksetzen. Probier jeden mit einer eingeladenen E-Mail. Jeder sollte sagen: *„Öffne deine Einladungs-E-Mail oder bitte uns, sie erneut zu senden.“*

Und formulier es vorsichtig. *„Für diese E-Mail gibt es eine offene Einladung“* ist in Ordnung. *„Diese E-Mail gehört einem Partner“* nicht: Jeder könnte E-Mails in dein Registrierungsformular tippen und herausfinden, welche Partner sind. Experten nennen das **Account Enumeration** (Konten ausforschen).

### 14. Sag, wofür die Einladung ist, und mach Links einmalig

„Aktiviere dein Konto“ reicht nicht. Menschen wollen wissen, wem sie beitreten, bevor sie ein Passwort festlegen.

**Probier das:** Nenn die Organisation und die Rolle auf der Einladungsseite: *„Du trittst der Example University als Hochschulpartner bei.“* Lass jeden Link **einmal** funktionieren und ablaufen (hier nach 48 Stunden). „Einladung erneut senden“ sollte einen neuen Link erzeugen und den alten abschalten. Teste dann, dass der alte Link wirklich tot ist.

### 15. Eine Ablehnung muss sichtbar und wahr sein

Die richtige Berechtigung reicht nicht. Menschen müssen verstehen, was passiert ist.

**Beispiel:** Ein Admin legte einen Partner an, die Einladungs-E-Mail konnte nicht gesendet werden, und die Seite sagte trotzdem „Einladung gesendet“. An anderer Stelle erschien eine Ablehnung in einem kleinen Pop-up, das nach vier Sekunden verschwand (einem **Toast**), also dachte die Person, es sei nichts passiert.

**Probier das:** Lass Ablehnungen auf dem Bildschirm, bis die Person etwas tut, nutz den echten Grund vom Server und zeig nie einen Erfolg, bevor der Server ihn bestätigt hat. Wenn eine E-Mail nicht gesendet werden konnte, sag es und biete „Erneut senden“ an.

## Teil 5: Wie du es wirklich testest

### 16. Zwei Testpartner, echte Daten, nichts kaputt

Mit einem Testpartner kannst du nur beweisen, dass er etwas **kann**. Du kannst nicht beweisen, dass er fremde Dinge **nicht** anfassen kann, weil es nichts Fremdes gibt.

**Probier das:**

- **Leg zwei an.** Erfinde zwei Partner mit klar benannten Daten („TEST Hochschule Eins“, „TEST Hochschule Zwei“), jeder mit einem Programm. Meld dich als Eins an und versuch, alles von Zwei zu lesen, zu ändern, Dateien dafür hochzuladen und zu löschen.
- **Nutz Plus-Adressen.** Gmail ignoriert alles nach einem `+`, also sind `du+partner1@gmail.com` und `du+partner2@gmail.com` getrennte Konten, die beide in **deinem** Postfach landen. Echte Einladungs-E-Mails, keine zusätzlichen Postfächer. (Eine Grenze: Die Anmeldung mit Google nutzt immer die Hauptadresse, für Social Login brauchst du also ein zweites echtes Google-Konto.)
- **Sei vorsichtig bei geteilten Daten.** Wenn deine Testdatenbank auch die Live-Datenbank ist, änder nur deine eigenen Testeinträge, lies alles andere, ohne es zu ändern, und schick eine Anfrage nach der anderen.
- **Führ eine Testliste.** Jeder Test bekommt eine Zeile mit dem, was du erwartest, und ein ✅ oder ❌, sobald er erledigt ist. Lass die ganze Liste nach jeder Korrektur erneut laufen und noch einmal auf der Live-Website, wenn sie veröffentlicht ist.
- **Räum auf.** Lösch am Ende die Testpartner, ihre Programme, Veranstaltungen und Dateien und prüf in der Datenbank, dass nichts übrig geblieben ist.

## Die Kurzfassung

- Verknüpf Partner mit ihren Sachen **über IDs**, über eine Mitgliedschaftstabelle. Nie über Namen.
- Vergib **Rollen** (Owner, Editor, Viewer) und prüf sie auf dem Server. Teste die schwächste.
- **Eine Angabe, ein Ort.** Zeig das Original, keine Kopie.
- Sperr **deine** Felder auf dem Server, erklär warum, und **trimm**, bevor du prüfst.
- Schließ jede Tür, die das normale Konto **vererbt**. Stopp Zahlungen vor dem Zahlungsanbieter.
- Sperr **Seiten**, nicht nur Daten. Schick Menschen an einen sinnvollen Ort.
- Zeig keine Knöpfe, die der Server ablehnt. Verstecken ist Komfort, keine Sicherheit.
- **Entwürfe** antworten allen draußen mit 404, auch über ihre Adresse.
- Ruf **jeden Endpunkt** mit dem Login des Partners und einer fremden ID auf. Nur 403/404 heißen „Nein“.
- Ein **400** beweist nichts. Prüf, dass die Berechtigung vor jedem Speichern kommt.
- Lies Berechtigungen bei jeder Anfrage **frisch**, nicht aus dem Login-Token.
- Schreib die Regeln für **„E-Mail hat schon ein Konto“** auf, bevor du programmierst.
- **Jeder Weg hinein** muss eine offene Einladung beachten, ohne zu verraten, wer Partner ist.
- Einladungen **nennen** die Organisation, funktionieren **einmal** und laufen ab.
- Ablehnungen **bleiben sichtbar** und sagen die Wahrheit.
- Teste mit **zwei Testpartnern** und Plus-Adressen, führ eine Testliste, dann räum auf.
