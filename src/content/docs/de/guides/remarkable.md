---
title: "Aperio auf dem reMarkable"
---

Aperio gibt es auch für das **reMarkable Paper Pro Move**. Du siehst dort deine
Termine und Aufgaben, legst neue an, änderst und löschst sie. Kalender,
Aufgabenlisten und Konten kommen vom [Abgleich](/de/guides/tutorial/09-synchronization/)
deiner anderen Geräte, oder du richtest sie auf dem Tablet ein.

Die App ist für Sehende gemacht: Das Tablet hat keinen Screenreader. Mit
Screenreader nimmst du Aperio am Computer oder am [Handy](/de/guides/mobile/).

## Was du brauchst

- Ein **reMarkable Paper Pro Move** im **Entwicklermodus**. Beim Einschalten
  dieses Modus löscht das Tablet alles, was darauf ist. Sichere deine Notizen
  vorher.
- **AppLoad**, das Aperio auf dem Tablet startet. Du installierst es mit
  [Vellum](https://github.com/vellum-dev/vellum). AppLoad 0.6 läuft auf den
  Systemversionen 3.28 und 3.29.
- Einen Computer und das USB-Kabel, um Aperio auf das Tablet zu kopieren.
- Einen **Abgleich**, den das Tablet selbst erreicht: WebDAV, SFTP oder FTPS.
  Google Drive und Dropbox gehen dort noch nicht, weil du dich dafür im Browser
  anmelden müsstest.
- Die **neueste Version** von Aperio auf deinen anderen Geräten. Aktualisiere sie,
  bevor das Tablet beitritt. Ältere gleichen danach nicht mehr ab, bis auch sie
  aktualisiert sind.

Schalte die **automatischen Updates** des Tablets aus. AppLoad muss mit jeder
neuen Systemversion erst nachziehen. Bis dahin startet Aperio nicht.

## Installieren

1. Lade `Aperio-…-remarkable.tar` von der
   [Seite mit den Veröffentlichungen](https://github.com/aperio-cal/remarkable/releases)
   herunter und nenne die Datei `aperio.tar`.
2. Verbinde das Tablet mit dem USB-Kabel und öffne auf dem Computer ein Terminal
   in dem Ordner, in dem die Datei liegt.
3. Kopiere sie auf das Tablet. Das Passwort steht in den Einstellungen des
   Tablets.

   ```sh
   scp -O aperio.tar root@10.11.99.1:/tmp/
   ```

4. Pack sie dort aus:

   ```sh
   ssh root@10.11.99.1 tar -xf /tmp/aperio.tar -C /home/root/xovi/exthome/appload
   ```

5. Öffne AppLoad auf dem Tablet, tippe oben rechts auf „Reload“ und dann auf
   Aperio.

## Der erste Start

Aperio fragt, **wo du bist**. Das Tablet kennt deine Zeitzone nicht. Such eine
Stadt und tippe sie an. Später änderst du sie in den Einstellungen.

Tippe dann auf **Dem Abgleich beitreten**. Gib denselben Ort und dieselbe
Passphrase ein wie auf deinen anderen Geräten. Danach sind deine Konten samt
Zugangsdaten da, und Aperio lädt die Kalender.

Braucht ein Konto eine Anmeldung im Browser, die nicht mitkommt, nennt Aperio es
dir. Seine Termine siehst du auf dem Tablet dann nicht.

## Bedienen

- Unter der Überschrift wechselst du zwischen **Tag**, **Woche** und
  **Aufgaben**.
- In der Woche öffnet ein Tipp auf den Namen eines Tages diesen Tag.
- Was nicht auf eine Seite passt, **blätterst** du um, statt zu rollen.
- Oben rechts legst du etwas an: im Kalender einen Termin für den gezeigten Tag,
  bei den Aufgaben eine Aufgabe. Im neuen Termin kannst du noch zur Aufgabe
  wechseln und zurück.
- Tippe auf einen Termin oder eine Aufgabe, um sie zu öffnen. Das **Kästchen**
  einer Aufgabe hakt sie ab.
- Tag und Uhrzeit tippst du in einem Monat und einem Raster an.
- Zum **Schließen** ziehst du oben in der Mitte nach unten. Speichere vorher:
  Was in einem offenen Formular steht, ist sonst weg.

### Ansicht

Unter **Ansicht** stellst du ein, was du siehst. Das gilt nur für dieses Tablet:

- **Tag** und **Woche** zeigt Aperio als **Liste** oder im **Stundenraster**.
- Einzelne **Kalender und Aufgabenlisten** blendest du aus und wieder ein.

Das Stundenraster reicht von 7 bis 22 Uhr. Hast du am Computer oder am Handy unter
„Sichtbare Stunden“ andere eingestellt, gelten diese auch hier. Was früher liegt,
steht über den Stunden, zusammen mit ganztägigen Terminen und Aufgaben ohne
Uhrzeit. Was später liegt, steht darunter.

**Drehst du das Tablet**, ordnet Aperio alles neu an. Im Querformat sind die Tage
der Woche breiter.

### Einstellungen

Die **Einstellungen** findest du im **Menü**. Sie gelten auf allen deinen Geräten:

- **Allgemein:** Sprache, Wochenanfang, Zeitschritte, Kalenderwochen und wie oft
  Aperio nach Neuem sieht.
- **Kalender:** die sichtbaren Stunden, abgesagte Termine und ob ausgeblendete
  Kalender für einen neuen Termin angeboten werden.
- **Aufgaben:** was ein Tipp auf das Kästchen macht, ob Aufgaben und
  Unteraufgaben einander folgen, zwei oder drei Prioritäten und mehr. Unter **Pro
  Aufgabenliste** legst du einiges davon für eine einzelne Liste fest.

Nur die **Zeitzone** gilt allein für dieses Tablet. Erinnerungen und Klänge
stellst du weiter am Computer oder am Handy ein.

### Konten

Unter **Einstellungen**, **Konten** fügst du ein Konto hinzu, prüfst die
Verbindung, änderst Zugangsdaten, benennst es um oder entfernst es. Fehlt einem
Konto auf dem Tablet das Passwort, steht das in der Liste, und du gibst es dort
ein.

Google, Microsoft 365, Webex und Dropbox melden dich auf einer Webseite an. Die
kann das Tablet nicht öffnen. Füge so ein Konto am Computer oder am Handy hinzu:
Mit verschlüsseltem Abgleich kommt es von dort fertig angemeldet auf das Tablet.

### Abgleich

Unter **Einstellungen**, **Synchronisierung** siehst du, worüber das Tablet
abgleicht und ob es zuletzt geklappt hat. Dort kannst du:

- **jetzt** abgleichen,
- ein **anderes Konto** dafür wählen oder den Abgleich **trennen**,
- die **Verschlüsselung** ein- und ausschalten und die Passphrase ändern,
- den **Namen** des Tablets ändern und Geräte aus der Liste nehmen,
- bei einem **Konflikt** wählen, welche Fassung gilt.

Das Aufräumen alter Daten und das Protokoll gibt es nur am Computer und am Handy.

## Was auf dem Tablet anders ist

- **Keine Erinnerungen.** Das Tablet kann sich nicht zu einer Uhrzeit melden. Die
  Erinnerungen eines Termins bleiben erhalten und klingeln auf deinen anderen
  Geräten.
- **Kein Mailprogramm.** Lädt dein Kalender die Teilnehmer nicht selbst ein, sagt
  Aperio dir nach dem Speichern, dass du ihnen Bescheid geben musst.
- Kontakte, Einladungen beantworten und Online-Meetings gibt es nur am Computer
  und am Handy.

## Wo deine Daten liegen

Alles liegt auf dem Tablet unter `/home/root/.local/share/aperio`. Die
Zugangsdaten stehen dort in einer Datei, die nur der Benutzer `root` liest. Einen
eigenen Schlüsselspeicher hat das Tablet nicht. Wer das Passwort deines Tablets
kennt und es in der Hand hat, kommt an sie heran.

## Aktualisieren und entfernen

Für eine neue Version schließt du Aperio auf dem Tablet und gehst dann noch
einmal die Schritte unter [Installieren](#installieren) durch. „Reload“ brauchst
du dafür nicht. Deine Daten bleiben.

Zum Entfernen löschst du Aperio und seine Daten:

```sh
ssh root@10.11.99.1 rm -r /home/root/xovi/exthome/appload/aperio /home/root/.local/share/aperio
```

Deine Kalender und der Abgleich bleiben davon unberührt.
