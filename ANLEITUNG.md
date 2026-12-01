# Mein WortSchatz – Anleitung

Vokabeltrainer Englisch für die 5. Klasse, passend zu **Lighthouse 1 (General Edition, Cornelsen)**.
Die App läuft im Browser, braucht kein Konto und speichert alles nur auf dem Tablet.

## 1. Adresse

Die App liegt auf GitHub Pages unter **https://swerner22.github.io/wortschatz/**.
Der Code liegt im Repository `swerner22/wortschatz`. Die Vokabeln deiner Tochter sind nicht darin, sie bleiben auf dem Tablet.

## 2. Auf dem Android-Tablet installieren

1. Die Adresse in **Chrome** öffnen.
2. Im Menü (⋮) auf **Zum Startbildschirm hinzufügen** bzw. **App installieren** tippen. In der App erscheint unter „Ich“ auch ein Knopf dafür.
3. Jetzt gibt es ein eigenes App-Symbol. Die App funktioniert danach auch ohne Internet.

## 3. So funktioniert die App

- **Wörter eintragen:** Knopf „Neues Wort“. Englisch, Deutsch, Unit und optional einen Beispielsatz eingeben. Mehrere deutsche Bedeutungen mit Komma trennen. „Speichern und weiter“ hält die Unit fest, so geht eine ganze Vokabelseite schnell.
- **Viele Wörter auf einmal:** Unter „Wörter“ oder in einer Unit auf „Viele Wörter eintragen“ tippen. Ein Wort pro Zeile im Format `Englisch ; Deutsch ; Beispielsatz` (Trennung auch mit `=` oder ` - `). Man kann auch zwei oder drei Spalten aus Excel oder Google Tabellen hineinkopieren oder eine .csv/.txt-Datei laden. Eine Vorschau zeigt vorher, was übernommen wird. Doppelte Wörter und Zeilen ohne Deutsch werden übersprungen.
- **Units:** Welcome und Unit 1 bis 5 sind angelegt. Weitere Units lassen sich unter „Wörter“ hinzufügen. Mit dem Stift-Symbol kann man sie umbenennen, z. B. mit dem Unit-Titel aus dem Buch.
- **Extra-Wortschatz:** acht Themenlisten mit allgemeinem Grundwortschatz (Schule, Familie, Tiere …). Sie sind zunächst ausgeschaltet und lassen sich unter „Wörter“ einzeln einschalten.
- **Karteikasten:** Jede Karte wandert bei richtiger Antwort ein Fach weiter (Abfrage nach 1, 2, 4, 7 und 14 Tagen) und bei falscher Antwort zurück in Fach 1. Auf der Startseite steht, wie viele Wörter heute fällig sind.
- **Üben:** Karteikarte (selbst einschätzen), Auswählen (4 Möglichkeiten) oder Schreiben (mit Rechtschreibprüfung). Bei „Fast!“ war nur ein Buchstabe falsch. Falsch beantwortete Wörter kommen am Ende der Runde noch einmal dran.
- **Zeiten:** alle englischen Zeiten mit Zeitstrahl, Bildung (Aussage, Verneinung, Frage), Verwendung, Signalwörtern und Beispielen zum Anhören. „Starte hier“ markiert die Zeiten, die zuerst drankommen.
- **Pronomen:** Personalpronomen, Objektform, Possessivbegleiter und -pronomen, Reflexivpronomen, this/that/these/those, Fragewörter sowie some/any.
- **Verben:** 150 unregelmäßige Verben mit Suche und Filtern (Grundverben, 3× gleich, zuletzt falsch). Tippen auf ein Verb zeigt, wie es in den Zeiten aussieht. Im **Trainer** tippt man die 2. und 3. Form ein, 10 Verben pro Runde, mit Münzen.
- **Vorlesen:** Das Lautsprecher-Symbol nutzt die englische Stimme des Tablets. Falls keine englische Stimme klingt: Android-Einstellungen → Sprache → Text-in-Sprache → Google-Sprachausgabe → Englisch (UK) installieren.
- **Belohnung:** 1 Münze pro richtiger Antwort, 5 Bonusmünzen pro Runde, dazu eine Tages-Serie 🔥.

## 4. Sicherung (wichtig)

Die Wörter liegen nur im Browser-Speicher des Tablets. Werden die Chrome-Daten gelöscht oder wird das Tablet zurückgesetzt, sind sie weg.
Unter **Ich → Sicherung schicken** entsteht eine Datei, die man z. B. per WhatsApp oder E-Mail an Papa schicken kann. Mit **Sicherung laden** wird sie wiederhergestellt.

## 5. App später ändern

Dateien im Repository ersetzen und in `sw.js` die Zeile `const VERSION = "wortschatz-v1";` hochzählen (v2, v3 …). Beim nächsten Öffnen mit Internet lädt das Tablet die neue Fassung. Die eingetragenen Wörter bleiben erhalten.

## 6. Vokabeln automatisch aufs Tablet (privates Repository)

Vokabel-Listen (CSV) liegen in einem **privaten** GitHub-Repository `swerner22/wortschatz-vokabeln`. Die App auf dem Tablet holt neue oder geänderte Dateien beim Öffnen von selbst ab, höchstens alle 5 Minuten. Mit „Ich → Jetzt abrufen“ geht es sofort.

- **Aufbau in der App:** Klasse (5–13) → Unit (1, 2, …) → Listen. Unter „Wörter“ und „Üben“ wählt man oben die Klasse. Jede Unit lässt sich aufklappen und als Ganzes oder Seite für Seite üben.
- **Eine Liste pro Datei:** Jede CSV wird eine eigene Liste. Beginnt der Dateiname mit einer Zahl, heißt die Liste „Vokabeln: Seite …“.
- **Ordner bestimmen Klasse und Unit:** `5. Klasse/Unit 2/230_Vokabeln.csv` (oder `Klasse 5/Unit 2/…`) → Klasse 5 · Unit 2. Nur `Unit 2/…` → Unit 2 der auf dem Gerät gewählten Klasse. Dateien ganz ohne Ordner landen wie bisher in Klasse 5 · Unit 1.
- **Von Hand zuordnen:** In der App eine Liste öffnen, Stift antippen, Klasse und Unit wählen. Diese Zuordnung bleibt, auch wenn die Datei später aktualisiert wird.
- **Format:** wie bei der Sammel-Eingabe, Kopfzeile `Englisch;Deutsch;Erläuterung` erlaubt.
- **Änderungen:** Wird eine Datei geändert, übernimmt die App neue Wörter und korrigierte Übersetzungen. Der Lernstand bleibt erhalten. Aus der Datei gelöschte Wörter bleiben in der App.
- **Lese-Schlüssel:** Das Tablet braucht einmalig einen GitHub-Token mit reinem Lesezugriff auf nur dieses Repository. Er wird nur auf dem Tablet gespeichert und ist nicht in Sicherungsdateien enthalten.
- **Einrichten per Link:** `https://swerner22.github.io/wortschatz/#token=DEIN_TOKEN` einmal auf dem Tablet in Chrome öffnen, alternativ Token unter „Ich → Vokabeln automatisch laden“ eintragen.
