---
title: "Aperio auf dem reMarkable"
---

Aperio gibt es auch für die **Tablets von reMarkable**. Du siehst dort deine
Termine und Aufgaben, legst neue an, änderst und löschst sie. Kalender,
Aufgabenlisten und Konten kommen vom [Abgleich](/de/guides/tutorial/09-synchronization/)
deiner anderen Geräte, oder du richtest sie auf dem Tablet ein.

Die App ist für Sehende gemacht: Das Tablet hat keinen Screenreader. Mit
Screenreader nimmst du Aperio am Computer oder am [Handy](/de/guides/mobile/).

:::note[Stand Januar 2027]
Eine fertige Version zum Herunterladen gibt es noch nicht. Die App läuft aber
schon auf einem Paper Pro Move, und diese Seite zeigt, wie du sie selbst dorthin
bekommst: mit der Datei, die GitHub aus jeder Änderung baut, oder mit einer, die
du selbst baust. Rechne mit Änderungen und mit dem einen oder anderen Fehler.
:::

## Was du brauchst

- Ein **Tablet von reMarkable** mit der Systemversion **3.28 oder 3.29**.
  Ausprobiert ist die App auf dem **Paper Pro Move** mit 3.29. Für das **Paper
  Pro**, das **Paper Pure** und das **reMarkable 1 und 2** bauen wir sie auch,
  aber dort hat sie noch niemand getestet. Probierst du es,
  [sag uns bitte, wie es lief](https://github.com/aperio-cal/aperio/issues).
- Einen **Computer mit einem Terminal** und das USB-Kabel. Windows, macOS und
  Linux bringen `ssh` und `scp` mit.
- Ein kostenloses **GitHub-Konto** für die fertige Datei.
- Für deine Kalender entweder den **Abgleich** deiner anderen Geräte über WebDAV,
  SFTP oder FTPS oder Konten, die du auf dem Tablet einrichtest. Google Drive und
  Dropbox gehen als Abgleich dort noch nicht, weil du dich dafür im Browser
  anmelden müsstest.
- Die **neueste Version** von Aperio auf deinen anderen Geräten, wenn das Tablet
  ihrem Abgleich beitreten soll. Aktualisiere sie vorher. Ältere gleichen danach
  nicht mehr ab, bis auch sie aktualisiert sind.

## Das Tablet vorbereiten

### 1. Den Entwicklermodus einschalten

Das reMarkable 1 und 2 brauchen ihn nicht. Dort beginnst du mit dem zweiten
Schritt.

:::caution
Beim Einschalten des Entwicklermodus **löscht das Tablet alles, was darauf ist**.
Gleiche deine Notizen vorher ab oder sichere sie. Der Modus schwächt außerdem den
Schutz des Tablets, zeigt bei jedem Start eine Warnung, und was du darin änderst,
deckt die Garantie des Herstellers nicht ab. Lies dir vorher
[die Seite von reMarkable dazu](https://developer.remarkable.com/documentation/developer-mode)
durch (englisch).
:::

1. Öffne auf dem Tablet **Settings**, **General**, **Paper Tablet**, **Software**,
   **Advanced**, **Developer mode** und folge den Schritten dort. Je nach Sprache
   des Tablets heißen die Punkte anders.
2. Schalte die **automatischen Updates** des Tablets aus. AppLoad, das Aperio
   startet, muss mit jeder neuen Systemversion erst nachziehen. Bis dahin startet
   Aperio nicht.
3. Schreib dir das **Passwort** auf. Es steht unter **Settings**, **General**,
   **Help**, **About**, **Copyrights and licenses** im Abschnitt „General
   information“.

### 2. AppLoad installieren

AppLoad ist eine freie Erweiterung, die Apps auf dem Tablet startet. Sie kommt aus
der Paketverwaltung **Vellum**. Beides gehört weder zu Aperio noch zu reMarkable.

1. Verbinde das Tablet mit dem USB-Kabel, öffne auf dem Computer ein Terminal und
   melde dich am Tablet an:

   ```sh
   ssh root@10.11.99.1
   ```

2. Installiere Vellum so, wie
   [seine eigene Anleitung](https://github.com/vellum-dev/vellum-cli#installation)
   es beschreibt (englisch).
3. Installiere dann AppLoad und dazu eine Erweiterung, die es startet:

   ```sh
   vellum add appload tripletap
   ```

4. **Drück den Einschaltknopf dreimal** schnell hintereinander. Das Tablet startet
   seine Oberfläche neu, und AppLoad steht im Menü. Dasselbe machst du nach jedem
   Neustart des Tablets.

## Aperio besorgen

### Die fertige Datei

GitHub baut die App aus jeder Änderung. Du musst dort angemeldet sein.

1. Öffne die
   [letzten erfolgreichen Läufe](https://github.com/aperio-cal/remarkable/actions/workflows/ci.yml?query=branch%3Amain+is%3Asuccess)
   und wähle den obersten.
2. Lade unten auf der Seite unter **Artifacts** die Datei für dein Tablet
   herunter. GitHub bewahrt sie 90 Tage auf.
   - **aperio-paper** für das Paper Pro, das Paper Pro Move und das Paper Pure,
   - **aperio-remarkable-1-2** für das reMarkable 1 und 2.
3. Entpack die ZIP-Datei. Darin liegt `aperio.tar`. Die bleibt gepackt.

### Selbst bauen

Für die Paper-Modelle kannst du die Datei auch selbst bauen. Das geht auf einem **Computer mit
64-Bit-ARM und Linux**, etwa einem Raspberry Pi mit 64-Bit-System, oder in einer
virtuellen Maschine auf einem Mac mit Apple-Chip. Seine glibc darf nicht neuer
sein als 2.39, sonst startet das Programm auf dem Tablet nicht: Ubuntu 22.04 und
24.04 und Debian 12 passen. Unsere Datei entsteht unter Ubuntu 22.04.

Du brauchst [Rust](https://rustup.rs), Git und einen C-Compiler
(`build-essential`).

```sh
git clone --recurse-submodules https://github.com/aperio-cal/remarkable
cd remarkable
cargo build --release --locked
cargo xtask bundle target/release/aperio aperio
tar -cf aperio.tar aperio
```

### Ohne Tablet ausprobieren

Auf jedem Computer mit Rust läuft die App auch in einem Terminal. Was du antippen
würdest, hat dort eine Nummer.

```sh
cargo run -- --text irgendein-ordner de
```

## Auf das Tablet kopieren

1. Verbinde das Tablet mit dem USB-Kabel und öffne auf dem Computer ein Terminal
   in dem Ordner, in dem `aperio.tar` liegt.
2. Kopiere die Datei. Das Passwort ist das von oben.

   ```sh
   scp -O aperio.tar root@10.11.99.1:/tmp/
   ```

3. Entpack sie dort:

   ```sh
   ssh root@10.11.99.1 tar -xf /tmp/aperio.tar -C /home/root/xovi/exthome/appload
   ```

4. Öffne AppLoad auf dem Tablet, tippe oben rechts auf „Reload“ und dann auf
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
- Hast du Check-in-Punkte, steht **Check-in** ganz oben am Tag. Dort hakst du ab,
  was auf ihn zutrifft.
- Tag und Uhrzeit tippst du in einem Monat und einem Raster an.
- Was Aperio dir meldet, steht unten auf der Seite. Ist etwas gelungen, verschwindet der
  Satz nach zehn Sekunden. Was schiefging, bleibt stehen, bis du tippst.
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

- **Allgemein:** Sprache, Datumsformat, Wochenanfang, Zeitschritte, Kalenderwochen
  und wie oft Aperio nach Neuem sieht.
- **Kalender:** die sichtbaren Stunden, abgesagte Termine und ob ausgeblendete
  Kalender für einen neuen Termin angeboten werden.
- **Aufgaben:** was ein Tipp auf das Kästchen macht, ob Aufgaben und
  Unteraufgaben einander folgen, zwei oder drei Prioritäten und mehr. Unter **Pro
  Aufgabenliste** legst du einiges davon für eine einzelne Liste fest.
- **Check-in:** die Punkte, mit denen du festhältst,
  [wie ein Tag war](/de/guides/tutorial/06-views/#check-in-wie-ein-tag-war). Ein
  Emoji dafür tippst du unter **Emoji auswählen** an, denn die Tastatur des Tablets
  hat keine.

Emojis zeigt Aperio auch in den Titeln von Terminen und Aufgaben: auf dem Paper Pro
und dem Paper Pro Move in Farbe, auf den anderen Tablets als Umriss.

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

## Wenn es nicht startet

- **Die Seite bleibt weiß:** Vielleicht ist es die Datei für die anderen Tablets.
  Sieh nach, [welche du brauchst](#die-fertige-datei).
- **AppLoad fehlt** nach einem Neustart: Drück den Einschaltknopf dreimal.
- **Aperio fehlt in AppLoad:** Tippe auf „Reload“. Fehlt es weiter, sieh nach, ob
  es auf dem Tablet den Ordner `/home/root/xovi/exthome/appload/aperio` gibt.
- **Nach einem Update des Systems** startet beides nicht: Melde dich mit `ssh` am
  Tablet an und führe `vellum upgrade` aus. Kennt AppLoad die neue Version noch
  nicht, musst du darauf warten.

Findest du sonst etwas, [melde es bitte](https://github.com/aperio-cal/aperio/issues).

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

Die Paper-Modelle verschlüsseln ihren Speicher selbst. Beim reMarkable 1 und 2
gehen wir davon aus, dass sie es nicht tun: Wer so ein Tablet findet, könnte die
Zugangsdaten auslesen. Aperio fragt dich dort deshalb einmal, bevor es die ersten
speichert.

## Aktualisieren und entfernen

Für eine neue Version schließt du Aperio auf dem Tablet, besorgst dir die neue
Datei und [kopierst sie](#auf-das-tablet-kopieren) wie beim ersten Mal. „Reload“
brauchst du dafür nicht. Deine Daten bleiben.

Zum Entfernen löschst du Aperio und seine Daten:

```sh
ssh root@10.11.99.1 rm -r /home/root/xovi/exthome/appload/aperio /home/root/.local/share/aperio
```

Deine Kalender und der Abgleich bleiben davon unberührt.
