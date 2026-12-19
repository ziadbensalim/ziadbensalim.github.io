---
title: "Partnerkonten: 12 Regeln, bevor Externe ihre eigene Ecke deiner Website verwalten"
date: 2026-12-19
description: "Expertentipps für eigene Konten externer Organisationen: Zugriff über IDs statt Namen verknüpfen, mit zwei Testpartnern testen, den Server angreifen statt nur die Seiten, jede geerbte Tür schließen, Entwürfe privat halten, bestehende Konten beim Einladen klären, jeden Anmeldeweg absichern und jede Angabe nur einmal speichern."
tags: ["Berechtigungen", "Sicherheit", "Testen", "Web-Architektur", "UX"]
---

„Partner sollen nur ihre eigene Einrichtung verwalten.“ Ein Satz in einem Ticket. Klingt nach einer Funktion. In Wahrheit ist es ein Versprechen über jede Seite, jeden Knopf und jeden Server-Endpunkt deiner Website, auch über die, an die niemand gedacht hat.

Hier sind die Regeln, die ich prüfe, bevor ich sage: „Ja, Partner können nur, was sie dürfen.“ Die Beispiele stammen aus einer Studienplattform, auf der Hochschulen eigene Konten bekommen, um ihre Seite zu bearbeiten und eigene Programme anzulegen.

## 1. Verknüpf Zugriff über eine ID, nie über einen Namen

Namen ändern sich. Leute benennen um, korrigieren Tippfehler, übersetzen. Wenn „dieser Partner gehört zu jener Hochschule“ durch den Vergleich zweier Namen bestimmt wird, reißt die Verbindung an dem Tag, an dem jemand einen davon ändert.

**Beispiel:** Partner konnten ein Programm anlegen, es aber nie wieder sehen. Ihre Liste wurde gefiltert, indem der Name der Hochschule mit dem Organisationsnamen des Partners verglichen wurde, und beide waren unterschiedlich geschrieben. Nachdem ein Admin die Hochschule umbenannt hatte, schlug das Anlegen eines Programms ganz fehl.

**Probier das:** Speicher die Verbindung als Zeile mit zwei IDs (Partner-ID, Hochschul-ID, Rolle). Benenn dann im Test die Hochschule um und prüf, dass sich für den Partner nichts ändert.

## 2. Teste mit zwei Testpartnern, nicht mit einem

Mit nur einem Testpartner kannst du nur beweisen, dass er etwas kann. Du kannst nicht beweisen, dass er fremde Dinge nicht anfassen kann, weil es nichts Fremdes gibt.

**Probier das:** Leg zwei erfundene Partner mit klar benannten Testdaten an („TEST Hochschule Eins“, „TEST Hochschule Zwei“), jeder mit einem Programm. Meld dich als Eins an und versuch, alles von Zwei zu lesen, zu bearbeiten, Dateien dafür hochzuladen und zu löschen.

## 3. Greif den Server an, nicht nur die Seiten

Ein versteckter Knopf schützt nichts. Jeder kann die Anfrage schicken, die der Knopf geschickt hätte. Die echte Regel lebt auf dem Server, also testest du sie dort.

**Beispiel:** Ich habe jeden Server-Endpunkt aufgelistet, den ein Partner missbrauchen könnte, und jeden mit der Anmeldung des Partners aufgerufen, nur mit Testdaten. Keiner ließ einen Partner etwas ändern, das ihm nicht gehörte. Ein paar antworteten mit „ungültige Anfrage“ (400) statt „verboten“ (403). Deshalb habe ich im Code geprüft, dass die Berechtigung geprüft wird, bevor irgendetwas gespeichert wird.

**Probier das:** Frag bei jedem Endpunkt: „Was, wenn ein Partner ihn mit einer fremden ID aufruft?“ Ein 403 ist die Antwort, die du willst. Alles andere braucht einen Blick in den Code, bevor du es sicher nennst.

## 4. Eine neue Rolle erbt jede Tür der alten

Partnerkonten bauen meist auf dem normalen Benutzerkonto auf. Damit bekommen sie still alles, was ein normaler Benutzer kann, außer du schließt es.

**Beispiel:** Hochschulpartner konnten die Seiten für Studierende öffnen, eine Bewerbung für ein Programm starten und sogar bis zur Kasse für ein Studierenden-Abo kommen.

**Probier das:** Schreib auf, was ein normaler Benutzer alles kann, und entscheide Punkt für Punkt, ob ein Partner das darf. Schließ die „Nein“-Punkte zuerst auf dem Server, dann versteck sie in der Oberfläche.

## 5. Zeig keinen Knopf, den der Server ablehnt

Der umgekehrte Fehler verwirrt genauso: ein Knopf, der da ist, aber immer scheitert.

**Beispiel:** Die Programmliste der Partner nutzte die Admin-Tabelle mit und zeigte deshalb einen Löschen-Knopf. Löschen dürfen nur Admins, also endete jeder Klick mit einem Fehler.

**Probier das:** Prüf bei jedem Knopf, den ein Partner sieht, ob der Server Ja sagen würde. Wenn nie, zeig ihn nicht.

## 6. Entwürfe sind privat, bis sie veröffentlicht sind

„Nicht veröffentlicht“ muss heißen, dass niemand von außen ihn lesen kann, nicht nur, dass er nicht im Menü steht.

**Beispiel:** Ein Programmentwurf war nirgends verlinkt, aber wer seine Nummer erriet, konnte ihn über den Server lesen.

**Probier das:** Leg einen Entwurf an, meld dich ab und öffne ihn über seine Adresse und über den Server. Mach dasselbe angemeldet als der andere Testpartner. Beide sollten „nicht gefunden“ bekommen.

## 7. Entscheide, was passiert, wenn die eingeladene E-Mail schon ein Konto hat

Du lädst `staff@uni.example` ein, aber diese Person hat sich letztes Jahr als normaler Benutzer registriert. Und jetzt? Konto weiterverwenden? Löschen? Ablehnen?

**Probier das:** Schreib die Regeln auf, bevor du programmierst. Meine: das alte Konto nur löschen, wenn es unbenutzt ist; wenn es echte Daten hat, warnen und nachfragen; wenn es zahlt oder ein Admin ist, ablehnen. Ist die E-Mail schon ein Partner oder schon eingeladen, ablehnen und auf „Einladung erneut senden“ verweisen.

## 8. Jeder Weg hinein muss Einladungen kennen

Eine eingeladene Person hat ein Konto ohne Passwort, bis sie die Einladung öffnet. Jeder Weg ins Konto muss das bemerken.

**Beispiel:** Ein eingeladener Partner, der „Mit Google fortfahren“ statt des E-Mail-Links anklickte, wurde als normaler Studierender angemeldet und übersprang die Einladung komplett. Auch die Registrierung mit derselben E-Mail gab den falschen Rat: „melde dich stattdessen an“, für jemanden ohne Passwort.

**Probier das:** Schreib jeden Weg ins Konto auf (Registrierung, Anmeldung mit Passwort, jedes Social-Login, Passwort zurücksetzen) und probier jeden mit einer eingeladenen E-Mail. Jeder sollte sagen: „Öffne deine Einladungs-E-Mail.“

## 9. Sag, wofür die Einladung ist

„Aktiviere dein Konto“ reicht nicht. Menschen wollen wissen, wem sie beitreten, bevor sie ein Passwort festlegen.

**Probier das:** Nenn die Organisation und die Rolle auf der Einladungsseite: „Du trittst der Example University als Hochschulpartner bei.“

## 10. Eine Angabe, ein Ort

Eine Kopie einer Angabe (etwa ein Name, der beim Einladen gespeichert wurde) stimmt am Tag, an dem sie entsteht, und läuft danach davon.

**Beispiel:** Nachdem eine Hochschule umbenannt wurde, zeigte die Partnerliste der Admins weiter den alten Namen, und die Suche nach dem neuen Namen fand ihren Partner nicht.

**Probier das:** Frag bei jedem angezeigten Wert: „Woher kommt der?“ Wenn es eine Kopie ist, lies stattdessen das Original, oder aktualisier die Kopie, sobald sich das Original ändert.

## 11. Manche Felder gehören dir, nicht dem Partner

Ein Partner soll seine Seite bearbeiten, aber nicht alles darauf. Manche Felder sind deine Entscheidungen: der offizielle Name, die Kontoart, wer eingeladen werden darf.

**Probier das:** Markier jedes Feld mit „Partner darf ändern“ oder „nur wir ändern“. Sperr die zweite Sorte auf dem Server mit einem klaren Grund („Nur wir können den offiziellen Namen ändern; ändere stattdessen den Anzeigenamen“) und zeig sie im Formular schreibgeschützt. Entfern außerdem Leerzeichen, bevor du ein Pflichtfeld prüfst: Ein Name nur aus Leerzeichen ist ein leerer Name.

## 12. Eine Ablehnung muss sichtbar und wahr sein

Die richtige Berechtigung reicht nicht. Menschen müssen verstehen, was passiert ist.

**Beispiel:** Ein Admin legte einen Partner an, die Einladungs-E-Mail schlug fehl, und die Seite sagte trotzdem „Einladung gesendet“. An anderer Stelle blitzte eine Ablehnung vier Sekunden auf und war weg.

**Probier das:** Lass Ablehnungen auf dem Bildschirm, bis die Person handelt, nutz den echten Grund vom Server und zeig nie einen Erfolg, bevor der Server ihn bestätigt hat.

## Die Kurzfassung

- Verknüpf Menschen und Einträge über IDs, nie über Namen. Benenn im Test um.
- Nimm zwei Testpartner und lass sie gegenseitig ihre Daten angreifen.
- Teste den Server direkt. Nur ein 403 beweist „Nein“; bei allem anderen lies den Code.
- Schließ jede Tür des Basiskontos, die Partner nicht haben sollen.
- Zeig keine Knöpfe, die der Server ablehnt.
- Entwürfe dürfen von außen nicht lesbar sein, auch nicht über ihre Adresse.
- Schreib die Regeln für „E-Mail hat schon ein Konto“ auf, bevor du programmierst.
- Jeder Weg hinein (Registrierung, Anmeldung, Social Login, Zurücksetzen) muss eine offene Einladung beachten.
- Nenn Organisation und Rolle auf der Einladung.
- Zeig den Originalwert, keine veraltete Kopie.
- Sperr deine Felder auf dem Server und erklär warum. Entfern Leerzeichen, bevor du prüfst.
- Ablehnungen bleiben sichtbar und sagen die Wahrheit.
