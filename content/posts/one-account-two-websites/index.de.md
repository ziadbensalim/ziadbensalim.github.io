---
title: "Ein Konto, zwei Websites: 14 Regeln für die Registrierung, die ich jedem Entwickler mitgeben würde"
date: 2026-12-11
description: "Expertentipps für Registrierung und E-Mail-Bestätigung, wenn zwei Websites ein Konto teilen: das funktionierende Formular übernehmen, Passwortregeln beim Tippen zeigen, jeden Fehler lesbar machen, sich merken, woher jeder Nutzer kam, jede E-Mail passend gestalten, jeden Absender finden und beim Angemeldet-Sein dem Server vertrauen, nicht dem Browser."
tags: ["Authentifizierung", "UX", "Formulare", "E-Mail", "Web-Architektur"]
---

Meine Aufgabe klang klein: *„Reparier das Registrierungsformular auf unserer zweiten Website und mach es wie das auf der ersten.“*

Dann stellte sich heraus, dass die beiden Websites **ein gemeinsames Kontosystem** haben. Wer sich auf der einen registriert, kann sich mit derselben E-Mail und demselben Passwort auf der anderen anmelden. Das Registrierungsformular war also nur die Haustür eines ganzen Hauses: Bestätigungs-E-Mails, Links, Anmeldeseiten, Erinnerungen. Hier ist, was ich darüber gelernt habe, wie Registrierung richtig funktioniert, besonders wenn sich zwei Websites die Konten teilen.

## Teil 1: Das Formular selbst

### 1. Erfinde kein zweites Registrierungsformular. Übernimm das, das funktioniert

Die erste Website hatte schon ein gutes Formular: Vorname, Nachname, E-Mail, Passwort, Passwort bestätigen, klare Meldungen und sichtbare Passwortregeln. Die zweite Website hatte ihre eigene, schwächere Version.

Mach sie gleich: dieselben Felder, dieselben Meldungen, dieselben Regeln. Wer die eine Website kennt, kennt dann auch die andere, und das Team pflegt **ein** Regelwerk statt zwei.

### 2. Zeig die Passwortregeln, während getippt wird

„Passwort zu schwach“ nach dem Klick auf Registrieren ist ein Ratespiel. Zeig die Regeln stattdessen direkt unter dem Feld: mindestens 12 Zeichen, ein Großbuchstabe, ein Kleinbuchstabe, eine Zahl, ein Sonderzeichen, keine Leerzeichen. Jede ist grau, bevor getippt wird, wird grün mit Häkchen, sobald sie erfüllt ist, und rot, wenn sie fehlt. Die Registrierung bleibt gesperrt, bis alle grün sind.

So korrigieren die Leute ihr Passwort nebenbei, statt zu raten. Noch ein Detail: Zeig die Feldfehler erst **nach** dem ersten Versuch und aktualisiere sie dann live. Niemand wird gern getadelt, bevor er überhaupt angefangen hat.

### 3. Jeder Fehler muss lesbar sein

Das war sehr wahrscheinlich der Fehler hinter der ursprünglichen Meldung. Der Server schickte Fehler als Objekt, etwa `{ error: { code, message } }`. Das Formular versuchte, das ganze Objekt als Text anzuzeigen. Das kann React nicht, also ging das Formular kaputt, statt eine Meldung zu zeigen. (An anderer Stelle zeigte sich derselbe Fehler als das berühmte `[object Object]`.)

**Regel:** Hol immer die **Meldung** heraus und halte einen Ersatztext wie „Registrierung fehlgeschlagen.“ bereit, falls es keine gibt.

### 4. Ein „Diese E-Mail gibt es schon“-Fehler sollte sagen, was als Nächstes zu tun ist

„E-Mail bereits registriert“ ist eine Sackgasse. Vergleich das mit: *„Diese E-Mail hat schon ein Konto. Es funktioniert auf beiden Websites, melde dich also einfach an.“* Dieselbe Tatsache, aber jetzt kennt der Nutzer den Ausweg.

## Teil 2: Wenn sich zwei Websites ein Konto teilen

### 5. Merk dir, woher jeder Nutzer kam

Die Datenbank speicherte nicht, **auf welcher Website** sich jemand registriert hatte. Ohne das kannst du weder die richtige E-Mail schicken noch die Leute an die richtige Stelle zurückbringen. Also habe ich es ergänzt.

Der Haken: Es muss **überall** gespeichert werden, wo ein Konto entsteht, nicht nur bei der Registrierung per E-Mail. Bei mir waren das die Registrierung per E-Mail, Google, ein weiterer Social Login und zwei Arten von Einladungen. Die Einladungen hatte ich zuerst übersehen; eine Suche im Code nach jeder Stelle, die einen Nutzer anlegt, hat sie gefunden.

Ältere Konten haben keinen Wert, also zählen sie zur ursprünglichen Website, und für sie ändert sich nichts.

**Architektur-Tipp:** Wenn du einer laufenden Datenbank eine Spalte hinzufügst, mach sie **optional** (sie darf leer sein). Der alte Code funktioniert weiter, der neue kann sie nutzen, und du kannst sie hinzufügen, bevor der neue Code live geht.

### 6. Jede E-Mail sollte wie die Website aussehen, die der Nutzer gewählt hat

Stell dir vor, du registrierst dich auf einer Website zum Sprachenlernen und bekommst eine E-Mail mit Namen, Logo und Signatur der **anderen** Website. Das verwirrt und sieht nach Phishing aus.

Gestalte jede E-Mail passend zur Website der Registrierung: Betreff, Logo, Farben, Fußzeile, Absendername und Signatur. Beide Versionen sagen außerdem klar, dass ein Konto auf beiden Websites funktioniert.

### 7. Finde jeden Absender, bevor du es „behoben“ nennst

Diese Bestätigungs-E-Mail wurde an **drei** Stellen verschickt: bei der Registrierung, über den Link „Erneut senden“ und über einen Admin-Knopf „Bestätigung erneut senden“. Zwei davon hatte ich angepasst. Eine Testerin bekam dann die alte E-Mail, von der dritten.

**Regel:** Zwei von drei Absendern zu reparieren heißt: Es ist immer noch kaputt. Bevor du „fertig“ sagst, such im Code nach **jedem** Aufruf dieser E-Mail.

### 8. Links müssen die Leute dorthin zurückbringen, wo sie angefangen haben

Der Bestätigungslink öffnete immer die Anmeldeseite der ersten Website, auch für Leute, die sich auf der zweiten registriert hatten. Jetzt öffnet er die Anmeldeseite der Website, auf der sie sich registriert haben, mit der Meldung „E-Mail bestätigt“.

Und denk an den sicheren Standardwert. Falls die Einstellung mit der Adresse der zweiten Website in der Produktion je fehlt, fällt der Link auf die echte Adresse der zweiten Website zurück, **nie** still und leise auf die andere Website.

**Regel:** Einstellungen können fehlen. Leg den sicheren Rückfallwert fest, bevor es passiert.

### 9. Sag den Leuten überall, dass das Konto geteilt ist

Wenn es ihnen niemand sagt, legen die Leute ein zweites Konto an oder glauben, sie könnten sich nicht anmelden. Sag es überall, wo sie sich das fragen könnten: bei der Registrierung, bei der Anmeldung, im Anmelde-Pop-up, das beim Klick auf „Bewerben“ erscheint, in den E-Mails und direkt nach der Bestätigung („Du kannst dich jetzt anmelden, hier oder auf der anderen Website“).

### 10. Schick Erinnerungen nur an die, für die sie gedacht sind

Erinnerungen wie „Vervollständige dein Profil“ gingen an **alle**, auch an Leute, die nur zum Lernen kamen und nie ein Profil brauchten. Jetzt gehen sie nur noch an Leute, die sich auf der Website registriert haben, auf der dieses Profil wichtig ist.

Ich habe den Filter an den echten Daten getestet, **nur lesend**: Von 26 Konten, die eine Erinnerung bekommen sollten, fiel genau das eine von der anderen Website heraus, und alle anderen bekamen sie weiterhin.

### 11. Hilf Leuten, die zwischen Registrierung und Anmeldung festhängen

Zwei kleine Dinge machen einen großen Unterschied:

- **Nach dem Klick auf den Link:** eine klare Meldung „E-Mail bestätigt, du kannst dich jetzt anmelden“.
- **Anmelden vor der Bestätigung:** Sag es deutlich und biete einen Knopf **„Bestätigungs-E-Mail erneut senden“** an. Gib ihm eine sinnvolle Grenze (zum Beispiel eine E-Mail alle 5 Minuten) und sag dem Nutzer, wie die Grenze lautet.

## Teil 3: Der Fehler, der sich im Browser versteckte

### 12. Vertrau beim Angemeldet-Sein dem Server, nicht dem Browser

Eine Testerin klickte auf den Bestätigungslink. Die Anmeldeseite sagte *„Du bist bereits angemeldet“* und schickte sie auf eine Seite, auf der sie… abgemeldet war. Dasselbe passierte direkt nach „Konto erstellen“.

Was los war: Der Browser hatte noch eine gespeicherte Anmeldung für ein Konto, das inzwischen gelöscht war. Die Anmeldeseite sah „es gibt eine gespeicherte Anmeldung“ und leitete weiter, ohne den Server zu fragen. Der Kopfbereich fragte den Server sehr wohl, bekam ein „Nein“ und zeigte korrekt „abgemeldet“. Die Besucherin sprang also zwischen zwei Seiten hin und her, die sich widersprachen, und kam nie zum Formular.

Die Lösung: Vor dem Weiterleiten fragt die Anmeldeseite den Server: *„Ist diese Anmeldung noch gültig?“*

- **Ja:** weiterleiten, wie bisher.
- **Nein:** die alte Anmeldung löschen und das Formular zeigen.
- **Der Server ist nicht erreichbar:** einfach das Formular zeigen. Nichts löschen.

**Regel:** Eine gespeicherte Anmeldung im Browser ist eine **Behauptung**, keine Tatsache. Jede Entscheidung, die zählt, sollte beim Server nachgeprüft werden.

## Teil 4: Wie man Registrierung echt testet

### 13. Teste mit echten Postfächern, auf jedem Weg, auf beiden Websites

Gmail ignoriert alles nach einem `+` in der Adresse. `deinname+test1@gmail.com` und `deinname+test2@gmail.com` sind also zwei verschiedene Konten, die beide in **deinem** Postfach landen. Damit hast du unbegrenzt echte Testkonten.

Dann geh **jeden** Weg durch: registrieren, bestätigen, erneut senden, das erneute Senden durch den Admin, anmelden vor der Bestätigung, anmelden auf der anderen Website, eine E-Mail, die es schon gibt, Anmeldung mit Google. Öffne die echten E-Mails und prüf Logo, Text und wohin jeder Link führt. Wenn du fertig bist, lösch die Testkonten.

### 14. Testschlüssel für den Bot-Schutz zeigen eine Warnung, und das ist in Ordnung

Registrierungsformulare haben oft eine „Bist du ein Mensch?“-Prüfung, etwa Cloudflare Turnstile. Lokal werden deine echten Schlüssel vielleicht abgelehnt, also nutzt du die **Testschlüssel** des Anbieters, die immer bestehen, aber eine rote Zeile *„For testing only“* zeigen.

Diese Zeile ist kein Fehler auf deiner Website. Liefere die Testschlüssel nur nie aus, und prüf, dass die Live-Website das normale Feld zeigt.

## Die Kurzfassung

- **Übernimm das Formular, das funktioniert**: dieselben Felder, Meldungen und Regeln auf beiden Websites.
- Zeig **Passwortregeln live**, grün, sobald sie erfüllt sind.
- **Fehler müssen lesbar sein**: die Meldung zeigen, mit Ersatztext.
- „E-Mail gibt es schon“ sollte sagen, **was als Nächstes zu tun ist**.
- **Speichere, wo sich jeder Nutzer registriert hat**, an jeder Stelle, an der ein Konto entsteht.
- **Gestalte jede E-Mail** passend zur Website der Registrierung.
- **Finde jeden Absender** einer E-Mail, bevor du es „behoben“ nennst.
- Links bringen die Leute **dorthin zurück, wo sie angefangen haben**, mit sicherem Rückfallwert.
- Sag **„ein Konto für beide“** überall, wo sich die Leute das fragen könnten.
- Schick Erinnerungen **nur an die, für die sie gedacht sind**.
- Nach der Bestätigung **sag es**. Vor der Bestätigung biete einen **Knopf zum erneuten Senden** an.
- Beim Angemeldet-Sein **dem Server vertrauen, nicht dem Browser**.
- Mit **echten Postfächern** und Plus-Adressen testen, auf jedem Weg, und danach aufräumen.
- Eine Testschlüssel-Warnung ist lokal in Ordnung. **Testschlüssel nie ausliefern.**
