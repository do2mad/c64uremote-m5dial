# Änderungen / Changelog

C64uRemote für den **M5Dial**. Neueste Version zuerst.

## v1.7.0 – 2026-12-27

### Deutsch

**Neu: Kernal wechseln.** Neuer Menüpunkt *Kernal* im Ring: Liste aller
Kernal-ROMs auf dem c64u, Wahl wird im Flash des c64u gespeichert (bleibt nach dem
Ausschalten), danach Neustart. Befehlskarte `CMD:KERNAL=<Datei>`.

**Neu: Konfiguration speichern und laden.** Neuer Menüpunkt *Config*:

- Speichert die ganze Einstellung des c64u als `.cfg` im Format des c64u – die
  Datei lässt sich auch im Menü des c64u laden und umbenennen, und umgekehrt.
- Speicherort wird jedes Mal erfragt: *in /Flash/config speichern?* (Vorwahl Ja),
  bei Nein Verzeichnis wählen.
- Name aus Kernal und Datum, z. B. `C64DolphinDos26_261227-1405.cfg`, bei mehr als
  31 Zeichen nur das Datum.
- Laden ist dauerhaft (im Flash des c64u) mit Neustart; vorher auf Wunsch Backup als
  `aktuell_<Datum>.cfg` (Vorwahl Nein).
- Network, Ethernet und WiFi werden nie gespeichert oder geladen.
- Befehlskarte `CMD:CFG=<Datei>`; unter *NFC-Cmd* stehen die Dateien aus
  `/Flash/config` zur Auswahl.
- Benötigt den FTP-Dienst des c64u (*Network Settings > FTP File Service*).

**Neu: Firmware-Update aus dem Internet.** *Settings → Firmware-Update* sucht auf
1mhz.de nach neuer Firmware und spielt sie auf. Jede Firmware ist signiert
(ECDSA P-256) und wird mit Prüfsumme geprüft; aufgespielt wird nur Firmware für
genau dieses Gerät und diese Sprache. Einmal am Tag sieht der M5Dial im Hintergrund
selbst nach und meldet eine neue Version (*Settings → Update-Suche*, ab Werk an);
aufgespielt wird nur nach Bestätigung.

**Wichtig:** Die Speicheraufteilung hat sich geändert (zwei Programmplätze). Version
1.7.0 muss deshalb **einmal** per USB/Webflash aufgespielt werden – „nicht löschen“
wählen, dann bleiben die Einstellungen erhalten. Danach gehen Updates über das Menü.

### English

**New: switch the Kernal.** New *Kernal* entry in the ring: list of all Kernal ROMs
on the c64u; the choice is saved to the c64u's flash (stays after power-off),
followed by a restart. Command card `CMD:KERNAL=<file>`.

**New: save and load the configuration.** New *Config* entry:

- Saves the complete c64u configuration as `.cfg` in the c64u's own format – the
  file can also be loaded and renamed in the c64u menu, and vice versa.
- The location is asked every time: *save in /Flash/config?* (default yes), with
  no you choose a directory.
- Name made of Kernal and date, e.g. `C64DolphinDos26_261227-1405.cfg`, the date
  only if longer than 31 characters.
- Loading is permanent (c64u flash) with a restart; optionally a backup as
  `current_<date>.cfg` first (default no).
- Network, Ethernet and WiFi are never saved or loaded.
- Command card `CMD:CFG=<file>`; *NFC-Cmd* offers the files from `/Flash/config`.
- Needs the c64u's FTP service (*Network Settings > FTP File Service*).

**New: firmware update from the internet.** *Settings → Firmware update* looks for
new firmware on 1mhz.de and installs it. Every firmware is signed (ECDSA P-256) and
checked against its checksum; only firmware for exactly this device and language is
installed. Once a day the M5Dial looks by itself in the background and reports a new
version (*Settings → Update check*, on by default); it installs only after you confirm.

**Important:** the memory layout has changed (two app slots). Version 1.7.0 must
therefore be installed **once** via USB/webflash – choose "do not erase" and your
settings are kept. Later updates go through the menu.

## v1.6.0 – 2026-11-19

### Deutsch

**Neu: c64u per Wake on LAN wecken.** Ab der c64u-Firmware 1.2 lässt sich der
c64u über WLAN aufwecken (im c64u unter *Power Settings* die Einstellung
*Wake on LAN* einschalten). Geweckt wird an die WLAN-MAC-Adresse, nicht an die
IP-Adresse.

- Die MAC holt sich der M5Dial selbst, sobald er den c64u einmal erreicht hat
  (`/v1/info`, Feld `wifi_mac`), und merkt sie sich dauerhaft.
- Fehlt der c64u ein paar Sekunden, öffnet sich die Rückfrage „c64u wecken?“ mit
  NEIN/JA (Drehen wählt, Drücken oder Tippen bestätigt) – einmal pro Ausfall. Nach dem Wecken schaut der M5Dial in kurzen Abständen nach, bis der c64u da ist.
- Solange der c64u fehlt, öffnet der Menüpunkt Power Off (dann „WECKEN“) dieselbe Rückfrage, statt auszuschalten. Ohne Bestätigung wird nie geweckt.
- Die MAC lässt sich auch in der `wifi.txt` vorgeben (`mac = …`).
- Wecken auch im Direktmodus: Der Weckruf geht dann an das eigene Funknetz des M5Dial.
  Von selbst gefragt wird dort nur, wenn ein Gerät angemeldet ist (der schlafende c64u)
  und trotzdem 15 s lang kein c64u antwortet.
- Die Rückfrage zeigt die Auswahl deutlich: Die gewählte Taste ist grün (JA)
  bzw. rot (NEIN) gefüllt, darunter steht, was die Bestätigung auslöst.
- POWER weckt auch direkt nach dem Einschalten, solange der c64u noch nicht
  geantwortet hat – und im Direktmodus auch dann, wenn kein c64u angemeldet ist.
- JA, bevor das WLAN steht: Es erscheint „WECKRUF FOLGT, SOBALD WLAN DA“, der
  Weckruf geht dann von selbst hinaus.
- Der Weckruf wird 30 s lang alle 0,7 s wiederholt, bis der c64u antwortet – ein
  schlafender c64u hört nur in Abständen ins WLAN. Einmal JA genügt.
- Ist der c64u nicht erreichbar und Wecken nicht möglich, meldet POWER „c64u
  NICHT ERREICHBAR“, statt nach dem Ausschalten zu fragen.

### English

**New: wake the c64u with Wake on LAN.** From c64u firmware 1.2 on the c64u can
be woken over WiFi (enable *Wake on LAN* under *Power Settings* on the c64u).
The wake-up goes to the WiFi MAC address, not to the IP address.

- The M5Dial fetches the MAC itself as soon as it has reached the c64u once
  (`/v1/info`, field `wifi_mac`) and keeps it.
- If the c64u is missing for a few seconds, the request "Wake c64u?" opens with
  NO/YES (turn to choose, press or tap to confirm) – once per outage. After waking, the M5Dial looks for the c64u at short intervals until it is there.
- While the c64u is missing, the Power Off menu item (then "WAKE") opens the same request instead of powering off. Nothing is woken without confirmation.
- The MAC can also be set in `wifi.txt` (`mac = …`).
- Wake-up in direct mode too: the wake-up then goes to the M5Dial's own WiFi.
  The request only opens by itself when a device is logged in (the sleeping c64u)
  and still no c64u answers for 15 s.
- The request shows the selection clearly: the selected button is filled green
  (YES) or red (NO), and below it the box says what confirming will do.
- POWER also wakes right after switching on, as long as the c64u has not
  answered yet – and in direct mode also when no c64u is logged in.
- YES before the WiFi is up: "WAKE-UP FOLLOWS WHEN WIFI IS UP" appears, and the
  call goes out by itself.
- The wake-up call is repeated every 0.7 s for 30 s until the c64u answers – a
  sleeping c64u only listens to the WiFi at intervals. One YES is enough.
- If the c64u cannot be reached and waking is not possible, POWER reports "c64u
  NOT REACHABLE" instead of asking to power off.

## v1.5.0 – 2026-10-18

### Deutsch

**Neu: mehrere Geräte im Direktmodus an einem Tisch.** Bisher hießen alle
Direktnetze `C64uRemote-Direct` – zwei Fernbedienungen nebeneinander kamen sich
in die Quere.

- Neuer Eintrag im WLAN-Menü: **Direkt-Nr.** Jeder Druck schaltet von *-* (ohne
  Nummer) über `C64uRemote-Direct-1` bis `-9` und zurück. Der neue Name wird kurz
  angezeigt; ein laufendes Direktnetz startet sofort damit neu.
- Jede Nummer nutzt ihren eigenen Funkkanal (1, 6, 11 im Wechsel); ohne Nummer
  bleibt es bei Kanal 6.
- Am c64u den jeweiligen Netznamen eintragen. Eine `direct_ssid` mit Nummer in der `wifi.txt` wirkt genauso.

**Neu: Firmware im Browser installieren.** Für alle, die keine
Programmierumgebung einrichten möchten: Fertige Images lassen sich über
https://1mhz.de/M5-webflash/ in Chrome oder Edge per USB-Kabel auf den M5Dial spielen (esptool-js).
Die Images enthalten keine Zugangsdaten; WLAN und c64u werden danach wie gewohnt
per Karte, `wifi.txt` oder Setup-Portal eingerichtet.

### English

**New: several devices in direct mode at one table.** Until now every direct
network was called `C64uRemote-Direct` – two remotes side by side got in each
other's way.

- New entry in the WiFi menu: **Direct no.** Every press steps from *-* (no
  number) through `C64uRemote-Direct-1` to `-9` and back. The new name is shown
  briefly; a running direct network restarts with it right away.
- Each number uses its own radio channel (1, 6, 11 in turn); without a number it
  stays on channel 6.
- Enter the matching network name on the c64u. A numbered `direct_ssid` in `wifi.txt` works the same way.

**New: install the firmware in the browser.** For everyone who does not want to
set up a development environment: ready-made images can be flashed onto the M5Dial
from https://1mhz.de/M5-webflash/ in Chrome or Edge over a USB cable (esptool-js). The images
contain no credentials; WiFi and the c64u are then set up as usual by card,
`wifi.txt` or setup portal.

## v1.4.0 – 2026-09-27

### Deutsch

**Neu: Direktmodus – ohne Router, z. B. auf Treffen.** Der M5Dial spannt auf Wunsch
selbst ein WLAN auf, und der c64u meldet sich direkt bei ihm an.

- Neue Einträge im WLAN-Menü: **Direktmodus** (an/aus) und **Direkt-Netz**
  (`192.168.4.x` oder `192.168.2.x`).
- Netz `C64uRemote-Direct`, Passwort `c64ultimate`. Der M5Dial hat die `.1`, der
  c64u bekommt per DHCP die `.64`. Eine eigene Seite zeigt, was am c64u
  einzutragen ist, und ob er schon verbunden ist.
- Meldet sich zuerst ein anderes Gerät an, sucht der M5Dial unter den angemeldeten
  Geräten weiter, bis der c64u antwortet.
- Ein zweiter Fernbediener kann sich als normaler Client ins Direktnetz
  einbuchen und spricht den c64u dann automatisch unter der `.64` an; seine
  Heimadresse bleibt erhalten.
- Wer ein gespeichertes Netz wählt oder eine WLAN-Karte auflegt, beendet den
  Direktmodus.
- Befehlskarten `CMD:DIRECT=192.168.4`, `CMD:DIRECT=192.168.2` und
  `CMD:DIRECT=OFF`, anzulegen unter *NFC-Cmd*.
- Die `wifi.txt` kennt dafür die Zeilen `direct`, `direct_ssid`, `direct_pass`
  und `direct_net`; *Auf SD sichern* schreibt sie mit heraus.

**WLAN im Heimnetz deutlich zuverlässiger.**

- Der eingebaute NFC-Leser hatte sein Funkfeld dauerhaft an und störte den
  WLAN-Empfang des M5Dial: Abfragen an den c64u liefen immer wieder ins Leere
  („connection refused“, „Target offline“), Spiele ließen sich nicht laden. Das
  Feld ist jetzt nur noch für die kurze Kartenprobe und während der
  Kartenbearbeitung an.
- Anfragen an den c64u (Abfragen, Befehle, Uploads) laufen über einen eigenen,
  schlanken HTTP-Weg: Verbindungsaufbau ohne blockierendes Warten, die Antwort
  wird vollständig gelesen; bis zu drei Verbindungsversuche.
- Netzname und Signalstärke werden höchstens einmal pro Sekunde beim
  WLAN-Treiber abgefragt statt tausendfach.
- Mesh-Netze (mehrere Zugangspunkte mit demselben Namen): Der M5Dial verbindet
  sich mit dem stärksten Zugangspunkt und wechselt bei dauerhaft schwachem
  Signal (unter −72 dBm) zu einem deutlich besseren.

Diese Version enthält außerdem alles aus **v1.3.0** und **v1.3.1** (siehe unten) –
beide sind nie als eigenes Release erschienen. Ab 1.4.0 tragen alle vier Geräte
wieder dieselbe Versionsnummer.

### English

**New: direct mode – no router, e.g. at meetings.** On request the M5Dial opens a
WiFi network of its own and the c64u connects to it directly.

- New entries in the WiFi menu: **Direct mode** (on/off) and **Direct net**
  (`192.168.4.x` or `192.168.2.x`).
- Network `C64uRemote-Direct`, password `c64ultimate`. The M5Dial has `.1`, the
  c64u gets `.64` via DHCP. A page of its own shows what to enter on the c64u
  and whether it is connected yet.
- If another device joins first, the M5Dial keeps looking among the connected
  devices until the c64u answers.
- A second remote can join the direct network as a normal client and then
  addresses the c64u at `.64` automatically; its home address is kept.
- Choosing a stored network or presenting a WiFi card ends direct mode.
- Command cards `CMD:DIRECT=192.168.4`, `CMD:DIRECT=192.168.2` and
  `CMD:DIRECT=OFF`, created under *NFC-Cmd*.
- `wifi.txt` has the lines `direct`, `direct_ssid`, `direct_pass` and
  `direct_net` for this; *Save to SD* writes them out as well.

**WiFi on the home network much more reliable.**

- The built-in NFC reader kept its RF field on permanently and disturbed the
  M5Dial's WiFi reception: requests to the c64u kept going nowhere
  ("connection refused", "Target offline"), games could not be loaded. The
  field is now only on for the short card probe and while a card is being
  processed.
- Requests to the c64u (queries, commands, uploads) go through an own, lean
  HTTP path: connecting without blocking waits, the reply is read completely;
  up to three connection attempts.
- Network name and signal strength are queried from the WiFi driver at most
  once per second instead of thousands of times.
- Mesh networks (several access points with the same name): the M5Dial
  connects to the strongest access point and switches to a clearly better one
  if the signal stays weak (below −72 dBm).

This version also contains everything from **v1.3.0** and **v1.3.1** (see below) –
neither was ever published as a release of its own. From 1.4.0 on, all four
devices carry the same version number again.

## v1.3.1 – 2026-09-25

### Deutsch

**Kein Einfrieren mehr, wenn der c64u nicht im Netz ist.** War der c64u aus
oder unter der eingestellten Adresse nicht zu finden, blieb das Bild auf dem
Startbild regelmäßig für rund zehn Sekunden stehen, und Drehknopf und Touch
reagierten so lange nicht. Ursache: `HTTPClient` wartet beim Verbindungsaufbau
von sich aus 5 s, und der Wiederholungsversuch aus v1.2.1 verdoppelte das. Die
Statusabfrage lief alle 15 s – das Gerät stand also die meiste Zeit.

- Der Verbindungsaufbau hat jetzt eine eigene Frist von 1 s
  (`kHttpConnectTimeoutMs`). Im Heimnetz antwortet der c64u in wenigen
  Millisekunden.
- Wiederholt wird nur noch ein *schnell* abgewiesener Aufruf (TCP-RST), nicht
  ein abgelaufener – dann ist schlicht niemand da.
- Gilt der c64u als nicht erreichbar, klopft die regelmäßige Statusabfrage
  zuerst mit einem nicht blockierenden TCP-Aufbau an. Die Anzeige läuft dabei
  ungebremst weiter; erst wenn sich der c64u meldet, folgt die HTTP-Abfrage.
- Der CPU-Takt wird erst nachgeladen, wenn der c64u erreichbar ist. Bisher blieb
  nach einem Start ohne c64u die Fehlermeldung stehen, auch wenn er später kam.

**Animationen ab Werk aus.** Das Startbild zeigt nach dem ersten Start bzw.
nach *Factory Reset* das ruhige Logo; die Effekte lassen sich unter *Settings →
Animations* einschalten. Bestehende Geräte behalten ihre gespeicherte Einstellung.

**Versionsnummer auf der Statusseite.** Ganz unten steht jetzt *Version* mit
Nummer und Datum, z. B. `1.3.1 (2026-09-25)`; dieselbe Angabe erscheint im
Startprotokoll auf der seriellen Konsole. Gepflegt wird sie über `kFwVersion`
und `kFwDate` am Anfang von `main.cpp`.

### English

**No more freezing when the c64u is not on the network.** With the c64u
switched off or not found at the configured address, the home screen regularly
froze for about ten seconds, and dial and touch did not respond meanwhile.
Cause: `HTTPClient` waits 5 s for the connection by default, and the retry from
v1.2.1 doubled that. The status query ran every 15 s - so the device was stuck
most of the time.

- Connection setup now has its own limit of 1 s (`kHttpConnectTimeoutMs`). On a
  home network the c64u answers within a few milliseconds.
- Only a *quickly* refused call (TCP RST) is retried, no longer one that timed
  out - then there is simply nobody there.
- While the c64u counts as unreachable, the periodic status query first knocks
  with a non-blocking TCP connect. The display keeps running smoothly; only once
  the c64u answers does the HTTP query follow.
- The CPU speed is only loaded once the c64u is reachable. Previously, after a
  start without the c64u, the error message stayed even when it showed up later.

**Animations off by default.** After the first start or a *Factory Reset* the
home screen shows the static logo; the effects can be switched on under
*Settings → Animations*. Existing devices keep their stored setting.

**Version number on the status page.** At the very bottom there is now
*Version* with number and date, e.g. `1.3.1 (2026-09-25)`; the same appears in
the boot log on the serial console. It is maintained via `kFwVersion` and
`kFwDate` at the top of `main.cpp`.

## v1.3.0 – 2026-09-22

### Deutsch

**Korrektur der SD-Verdrahtung (Port B).** In der Dokumentation waren an Port B
die beiden Signalpins vertauscht. Richtig ist: **gelbe Ader (Pin 3) = G2 =
MISO**, **weiße Ader (Pin 4) = G1 = CS**. Wer nach der alten Anleitung verdrahtet
hat, bekommt *KEINE SD-KARTE* und muss nur diese zwei Adern tauschen. Die
Firmware selbst war richtig; korrigiert sind technische Dokumentation, README
und die Kommentare in `main.cpp`.

**Den M5Dial selbst ausschalten – drei Wege.**

- Im Ring-Menü auf **c64u Power Off** die Taste oder das Symbol **1,5 s
  halten**. Kürzer gedrückt bleibt es das gewohnte Ausschalten des C64 mit
  Abfrage.
- **Einstellungen → M5Dial Power Off**, direkt nach *WLAN*, zweimal drücken.
- **Befehlskarte `CMD:M5OFF`** (in *NFC-Cmd* als *M5Dial Power Off*). In den
  ersten 8 s nach dem Start wird sie ignoriert, damit eine aufliegende Karte das
  Gerät nicht sofort wieder abschaltet.

Im Akkubetrieb geht G46/HOLD auf LOW (Ruhestrom rund 2 µA); die Taste schaltet
wieder ein. Am USB-Kabel schläft das Gerät stattdessen, bis die Taste gedrückt
wird. Neues Kapitel *Akkubetrieb und Ausschalten* in beiden Handbüchern.

**Klarere Texte.** Das Menüsymbol heißt jetzt *c64u Power Off*, die Abfragen
*c64u OFF? NOCHMAL!* bzw. *M5DIAL OFF? NOCHMAL!* – so ist immer klar, welches
Gerät ausgeht.

**Verbindungsstatus im Ring-Menü sichtbar.** Der grüne Statuspunkt oben lag
unter dem Power-Off-Symbol. Im Ring-Menü zeigt jetzt das Status-Symbol (i) die
Verbindungsfarbe (grün / blau / gelb / rot).

Hinweis: v1.3.0 gibt es nur für den M5Dial.

### English

**SD wiring correction (Port B).** The documentation had the two signal pins on
Port B swapped. Correct is: **yellow wire (pin 3) = G2 = MISO**, **white wire
(pin 4) = G1 = CS**. Anyone who wired it according to the old instructions gets
*KEINE SD-KARTE* and only has to swap these two wires. The firmware itself was
right; fixed are the technical documentation, README and the comments in
`main.cpp`.

**Switching the M5Dial itself off - three ways.**

- In the ring menu on **c64u Power Off**, **hold** the button or the icon for
  **1.5 s**. A shorter press stays the usual C64 power-off with prompt.
- **Settings → M5Dial Power Off**, directly after *WiFi*, press twice.
- **Command card `CMD:M5OFF`** (listed in *NFC-Cmd* as *M5Dial Power Off*). It
  is ignored for the first 8 s after start, so a card lying on the device does
  not switch it straight off again.

On battery G46/HOLD goes LOW (about 2 µA standby); the button switches it back
on. With the USB cable attached the device sleeps instead until the button is
pressed. New chapter *Battery operation and switching off* in both manuals.

**Clearer texts.** The menu icon is now called *c64u Power Off*, the prompts
*c64u OFF? AGAIN!* and *M5DIAL OFF? AGAIN!* - so it is always clear which device
goes off.

**Connection status visible in the ring menu.** The green status dot at the top
sat under the Power Off icon. In the ring menu the Status icon (i) now shows the
connection colour (green / blue / yellow / red).

Note: v1.3.0 exists for the M5Dial only.

## v1.2.1 – 2026-09-04

### Deutsch

**Stabilere Verbindung zum c64u.** Der HTTP-Server der Ultimate-Firmware weist
gelegentlich eine Verbindung ab („connection refused"), auch wenn Netz und
Adresse in Ordnung sind. Das führte bisher sofort zu *FAILED* und zu *Not
reached* in der Statuszeile.

- Ein abgewiesener Aufruf wird nach kurzer Pause **einmal automatisch
  wiederholt**. Nur bei Transportfehlern – dann ist beim c64u nichts
  angekommen, ein Befehl kann sich also nicht doppeln.
- Der zyklische Verbindungstest kostet nur noch **eine statt zwei Anfragen**,
  wenn kein Passwort hinterlegt ist. Die zweite war byte-gleich mit der ersten.
- Beim **Wiederverbinden** wird zuerst wieder das Netz versucht, mit dem es
  zuletzt geklappt hat. Sind zwei Netze gespeichert und nur eines ist
  erreichbar, wurde vorher nach jedem Aussetzer jedes zweite Mal zehn Sekunden
  am toten Netz gewartet.
- Ein Tastendruck wird **sofort** mit einem kurzen Ton bestätigt; die
  Rückmeldung über Erfolg oder Fehler kommt danach. Vorher piepte das Gerät
  erst nach dem Netzwerkaufruf – bei zähem Netz wirkte es dadurch, als sei die
  Taste nicht angekommen.

Hinweis: v1.2.0 gab es nur für Core und CoreS3 (Akkuanzeige). Ab dieser Version
laufen wieder alle vier Geräte auf demselben Stand.

### English

**More robust connection to the c64u.** The HTTP server of the Ultimate firmware
occasionally refuses a connection ("connection refused") even though network and
address are fine. Until now that immediately produced *FAILED* and *Not reached*
in the status line.

- A refused call is **retried once automatically** after a short pause. Only on
  transport errors - nothing reached the c64u then, so a command cannot be
  doubled.
- The periodic connection test now costs **one request instead of two** when no
  password is stored. The second one was byte-identical to the first.
- When **reconnecting**, the network that last worked is tried first. With two
  networks stored of which only one is reachable, every other reconnect used to
  waste ten seconds on the dead one.
- A key press is acknowledged **immediately** with a short tone; the result,
  success or failure, follows afterwards. Previously the device only beeped
  after the network call - on a sluggish network that made it look as if the
  press had been lost.

Note: v1.2.0 existed for the Core and CoreS3 only (battery indicator). From this
version on all four devices are back on the same footing.

## v1.1.0 – 2026-09-03

### Deutsch

**Neu: Joystickports am C64 tauschen.** Manche Spiele wollen den Joystick in
Port 1, andere in Port 2 – jetzt lässt sich das umschalten, ohne das Kabel
umzustecken.

- Der Menüpunkt **Connection Test** ist zu **Joystick Swap** geworden (mit eigenem Symbol). Die gleiche Prüfung löst weiterhin ein Druck auf der *Status*-Seite aus. Jedes Auslösen schaltet zwischen *Normal* und *Swapped* um.
- Neue Einstellung **Joystick** (hinter *Disk Drive*): zeigt den aktuellen Stand und
  schaltet durch **alle** Werte, die der c64u meldet – je nach Firmware auch
  *WASD Port 1* und *WASD Port 2*.
- Neue Befehlskarten: `CMD:JOY` schaltet um, `CMD:JOY=NORMAL`, `=SWAPPED`,
  `=WASD1`, `=WASD2` setzen fest. Beim Anlegen einer Karte stehen die
  Joystick-Werte zwischen den festen Befehlen und den CPU-Stufen; das Kürzel
  rechts (*JOY* / *CPU*) trennt die beiden Blöcke.
- Die Aktion lässt sich zusätzlich als Kurzbefehl auf einen langen
  Tastendruck legen (*Joy Swap*).
- Handbücher und README auf den neuen Stand gebracht.

**Hintergrund:** Die ReST-API der Ultimate-Firmware hat dafür keinen eigenen
`machine:`-Befehl. Die Belegung ist ein Konfigurationseintrag – im Test
*Joystick Swapper* in der Kategorie *U64 Specific Settings*. Gesetzt wird sie
über `PUT /v1/configs/<Kategorie>/<Eintrag>?value=…`, genau wie die CPU-Stufe.
Kategorie und Eintragsname sucht die Firmware zur Laufzeit (Schlüsselwort
„Joystick"), damit eine Umbenennung in einer künftigen Ultimate-Version nichts
kaputt macht.

### English

**New: swap the joystick ports on the C64.** Some games want the joystick in
port 1, others in port 2 – this can now be toggled without moving the cable.

- The menu entry **Connection Test** has become **Joystick Swap** (with its own icon). The same check is still triggered by a press on the *Status* page. Every trigger toggles between *Normal* and *Swapped*.
- New setting **Joystick** (after *Disk Drive*): shows the current state and steps
  through **every** value the c64u reports – depending on the firmware also
  *WASD Port 1* and *WASD Port 2*.
- New command cards: `CMD:JOY` toggles, `CMD:JOY=NORMAL`, `=SWAPPED`, `=WASD1`,
  `=WASD2` set a fixed value. When writing a card the joystick values sit
  between the fixed commands and the CPU steps; the tag on the right
  (*JOY* / *CPU*) tells the two blocks apart.
- The action can also be assigned to a long press as a shortcut
  (*Joy Swap*).
- Manuals and README brought up to date.

**Background:** the ReST API of the Ultimate firmware has no dedicated
`machine:` command for this. The mapping is a configuration item – in testing
*Joystick Swapper* in the category *U64 Specific Settings*. It is set through
`PUT /v1/configs/<category>/<item>?value=…`, exactly like the CPU speed. The
firmware looks the category and item name up at runtime (keyword "Joystick") so
that a renaming in a future Ultimate version does not break anything.

## v1.0.0 – 2026-08-24

Erste Veröffentlichung als eigenes Repository: Firmware in deutscher und
englischer Fassung, Handbücher als PDF, MIT-Lizenz.

First release as its own repository: firmware in a German and an English
edition, manuals as PDF, MIT licence.
