# Persona-Durchläufe

Testmethode zu `LASTENHEFT.md` §9. Jede Persona ist ein typischer Nutzer
mit Ziel, Technik und Erfolgskriterium. Ein Durchlauf spielt den Einsatz
Schritt für Schritt gegen das Lastenheft (Schreibtischtest) und ab M3 gegen
das laufende Programm (Abnahmetest).

Bewertung je Schritt: ✅ abgedeckt · ⚠ abgedeckt, aber Lücke oder Hürde ·
✗ fehlt · ⏸ bewusst später (Priorität L).

Erster Durchlauf: 2026-10-08, gegen das Lastenheft. Befunde → §8.
P8–P10 gehören zum Show-Modus (`LASTENHEFT-SHOW.md`).

---

H.n: Hardware-Prüfpunkte, offene in #262 und #263.

## P1 Ehrenamtliche Technik in einer Kirchengemeinde

**Steckbrief**: Miriam, 52, macht seit zwei Jahren sonntags den Stream.
Keine Ausbildung, liest Anleitungen, hat Angst, live etwas kaputt zu machen.
Technik: ein Mini-PC mit Intel-Grafik, 3 PTZ-Kameras über NDI, USB-Mischpult,
Beamer im Saal für Liedtexte. Ziel: Gottesdienst auf YouTube, Liedtexte im
Saal und im Stream. **Erfolg**: Start bis Sendung in unter 10 Minuten, keine
Panne, die das Publikum sieht.

| # | Schritt | Anforderung | Bewertung |
|---|---|---|---|
| 1 | Programm starten, letzte Show öffnet sich | UI.12, SHW.5 | ✅ |
| 2 | Kameras sind da, PTZ-Positionen "Kanzel", "Altar", "Band" als eigene Inputs | SRC.10, PER.3 | ✅ |
| 3 | Liedtexte als Folien aus PDF oder Textdatei laden, mit Pfeiltaste weiter | SRC.28 (K), GFX.8 | ⚠ Präsentation nur Kann; Textfolien aus Liste fehlen als Vorlage |
| 4 | Beamer zeigt nur Liedtext, Stream zeigt Kamera + Liedtext unten | OUT.2, OUT.3, SWI.10 | ✅ (Ausgang 2 = Mix-Input mit Liedtext) |
| 5 | Ton vom Mischpult, Audio folgt Video aus | SRC.9, AUD.5 | ✅ |
| 6 | Stream zu YouTube starten | STR.1–3 | ✅ |
| 7 | Bedienung ohne Überforderung: nur die nötigen Knöpfe | UI.7 (K) | ⚠ Einfacher Modus nur Kann |
| 8 | Intel-Grafik reicht für 3 Kameras + Stream | NFA.1–2 | ⚠ Budget nur für NVIDIA gemessen (M5b) |
| 9 | Versehentliches Stoppen verhindern | AUT.11, UI.10 | ✅ |
| 10 | Nächste Woche: Show-Vorlage "Gottesdienst" statt alles neu | SHW.3 | ⚠ keine Vorlagen/Assistent |

**Befunde**: B1 Einfacher Modus, B2 Textfolien/Präsentation, B3 Show-Vorlagen
und Einrichtungsassistent.

---

## P2 Freiberuflicher Konferenztechniker

**Steckbrief**: Deniz, 38, Veranstaltungstechniker, betreut Hybrid-Konferenzen.
Technik: Workstation mit NVIDIA-Karte, 4 Kameras über SDI (DeckLink), 2 Beamer,
Notebooks der Vortragenden, Stream + Aufnahme je Vortrag. Ziel: zwei Tage,
30 Vorträge, ohne Ausfall. **Erfolg**: jeder Vortrag als eigene Datei, Stream
ohne Unterbrechung, Vortragende sehen ihre Restzeit.

| # | Schritt | Anforderung | Bewertung |
|---|---|---|---|
| 1 | SDI-Kameras einbinden | SRC.1 | ✅ |
| 2 | Folien vom Notebook der Vortragenden ohne Software-Installation | SRC.18 (K), CAL ⏸ | ⚠/⏸ Bildschirm entfernt nur Kann; Browser-Freigabe hängt an Gästen (später) |
| 3 | Bauchbinden aus CSV mit Name/Titel je Vortrag | DAT.1, DAT.4, GFX.3 | ✅ |
| 4 | Countdown "Pause endet in" | GFX.9 | ✅ |
| 5 | Bühnenmonitor für Vortragende: Restzeit, Uhr, Nachricht von der Regie | — | ✗ fehlt |
| 6 | Beamer 1 Folien, Beamer 2 Kamera + Folien, Stream mit Bauchbinde | OUT.2–3, SWI.10, OVL.5 | ✅ |
| 7 | Aufnahme je Vortrag: neue Datei per Taste, Name aus Datenquelle | REC.1, REC.5 | ⚠ Dateiname aus Datenquelle fehlt |
| 8 | Einzelaufnahme aller Kameras für den Schnitt | MCR.1 | ✅ |
| 9 | Zwei Tage Betrieb ohne Neustart | NFA.7 | ✅ (8 h Soak; 2 Tage nicht gefordert) |
| 10 | Tonregie sitzt an eigenem Rechner | — | ✗ nur eine GUI vorgesehen |

**Befunde**: B4 Bühnenmonitor, B5 Bildschirm vom Notebook per Browser,
B6 Aufnahme-Dateiname aus Daten, B7 mehrere Bedienplätze, B8 Dauerbetrieb
über mehrere Tage.

---

## P3 Streaming einer Amateur-Fußballliga

**Steckbrief**: Jonas, 24, Vereinsmitglied, technikaffin, kleines Budget.
Technik: Gaming-Notebook, 2 Kameras über SRT von Handys/Encodern, Stream Deck,
mobiles Internet. Ziel: Spiele live mit Spielstand und Uhr, Tore wiederholen.
**Erfolg**: Spielstand per Tastendruck, Tor-Wiederholung in unter 10 s.

| # | Schritt | Anforderung | Bewertung |
|---|---|---|---|
| 1 | Handy-Kameras über SRT, wackliges Netz | SRC.12, NFA.5 | ✅ |
| 2 | Handy direkt im Browser als Kamera (WHIP) | SRC.14 | ✅ |
| 3 | Spielstand-Grafik mit Teamnamen, Tore per Stream-Deck-Taste | GFX.12, API.9, AUT.1 | ✅ |
| 4 | Spieluhr läuft, Halbzeit stoppt | GFX.9 | ✅ |
| 5 | Tor: letzte 8 s in Zeitlupe zeigen | RPL ⏸, SRC.19 ⏸ | ⏸ Wiederholung später; keine einfache Alternative |
| 6 | Stinger zwischen Wiederholung und Live | SWI.7 | ✅ |
| 7 | Mobilfunk schwankt: Stream passt sich an oder puffert | STR.3, STR.5 | ⚠ keine automatische Bitratenanpassung |
| 8 | Notebook-Akku, Hitze: Warnung vor Überlast | PER.7 | ✅ |

**Befunde**: B9 einfache Wiederholung über Video-Verzögerung (SRC.19) vorziehen,
B10 adaptive Bitrate bei instabiler Leitung.

---

## P4 Streamerin auf Twitch

**Steckbrief**: Lea, 29, Vollzeit-Creatorin, kennt OBS gut. Technik: Desktop
mit AMD-Grafik, Kamera, Greenscreen, Spiel auf demselben Rechner, Alerts und
Chat als Webseiten. Ziel: horizontaler Stream auf Twitch und gleichzeitig
hochkant auf TikTok. **Erfolg**: Umstieg von OBS in einem Abend, keine
Ruckler im Spiel.

| # | Schritt | Anforderung | Bewertung |
|---|---|---|---|
| 1 | Spiel als Fenster aufnehmen, mit Spielton | SRC.17, SRC.9 | ✅ |
| 2 | Kamera mit Greenscreen keyen | PRC.6 | ✅ |
| 3 | Alerts und Chat als Webseiten mit Transparenz, Videos mit H.264 | GFX.6, GFX.20 | ✅ |
| 4 | Zwei Streams: 16:9 auf Twitch, 9:16 mit anderem Layout auf TikTok | STR.1, STR.6, SWI.10, OUT.2 | ✅ (Mix-Input als eigenes Layout) |
| 5 | Mikrofon: Rauschunterdrückung | AUD.10, AUD.11 | ✅ (Plugins) |
| 6 | AMD-Grafik: Encode und Spiel parallel | NFA.1 | ⚠ AMD erst in M5b geprüft |
| 7 | Szenen aus OBS übernehmen | — | ✗ kein Import; Umstieg kostet Zeit |
| 8 | Hotkeys global, auch wenn das Spiel im Vordergrund ist | AUT.12 | ✅ über das GlobalShortcuts-Portal (KDE, GNOME 48+) |

**Befunde**: B11 globale Tastenkürzel, B12 Import von OBS-Szenen (Kann),
B13 AMD-Abnahme früher.

---

## P5 Broadcast-Ingenieur im Regionalsender

**Steckbrief**: Thomas, 47, Systemintegration, denkt in Signalwegen und
Redundanz. Technik: Server im Rack ohne Monitor, SDI über DeckLink, Tally
über TSL, Steuerung durch eine Automation, Überwachung im Leitstand.
Ziel: lmix als Grafik- und Ersatzmischer in eine bestehende Anlage.
**Erfolg**: läuft headless, meldet seinen Zustand, übersteht Fehler.

| # | Schritt | Anforderung | Bewertung |
|---|---|---|---|
| 1 | Betrieb ohne Monitor und ohne GUI, Show beim Start laden | — | ✗ headless nicht gefordert |
| 2 | GUI von einem anderen Rechner verbinden | — | ✗ (siehe B7) |
| 3 | SDI ein und aus, Key+Fill | SRC.1, OUT.4, OUT.5 | ✅ |
| 4 | Tally per TSL UMD an den Mischer | PER.1 | ⚠ nur "generisch", TSL nicht genannt |
| 5 | Steuerung durch Automation | API.1–10 | ✅ |
| 6 | Zustand an Monitoring (Metriken, Alarme) | — | ✗ fehlt |
| 7 | Timecode in Aufnahmen, Takt von außen | — | ✗ fehlt |
| 8 | GUI-Absturz ändert nichts an Program | NFA.6 | ✅ |
| 9 | Steuerung über OSC aus der Lichtregie | — | ✗ OSC nicht gefordert |

**Befunde**: B14 Headless-Betrieb, B15 Monitoring-Schnittstelle, B16 Timecode,
B17 TSL UMD ausdrücklich, B18 OSC als Steuerweg.

---

## P6 Medienzentrum einer Hochschule

**Steckbrief**: Frau Dr. Petersen, 61, Dozentin; der Raum wird vom
Medienzentrum vorbereitet. Technik: festes Pult im Hörsaal, eine Kamera,
Pult-PC mit Folien, Funkmikrofon. Ziel: Vorlesung aufzeichnen und live ins
Lernportal. **Erfolg**: ein Knopf, nichts falsch machen können.

| # | Schritt | Anforderung | Bewertung |
|---|---|---|---|
| 1 | Medienzentrum legt Show-Vorlage "Hörsaal 3" an | SHW.1 | ⚠ keine Vorlagen (B3) |
| 2 | Aufnahme und Stream starten nach Stundenplan automatisch | — | ✗ kein Zeitplan |
| 3 | Dozentin sieht nur "Start", "Pause", "Ende" | UI.7 (K), WEB.1 | ⚠ Web-Tastenseite geht, einfacher Modus nur Kann |
| 4 | Folien vom Pult-PC als Bildschirmaufnahme | SRC.17 | ✅ |
| 5 | Kamera + Folien als Bild-in-Bild | LAY.1 | ✅ |
| 6 | Aufnahme landet mit Datum und Kursname im Ordner | REC.5 | ⚠ Kursname aus Zeitplan fehlt (B6) |

**Befunde**: B19 Zeitplan (Show laden, Aufnahme/Stream starten und stoppen),
dazu B1, B3, B6.

---

## P7 Video-Operator im Theater

**Steckbrief**: Kim, 33, Bühnenvideo, arbeitet nach Cues aus dem Inspizienten-
Pult. Technik: 2 Projektoren, Zuspieler-Videos, Live-Kamera auf der Bühne,
Lichtpult sendet OSC/MIDI. Ziel: Szenenwechsel exakt auf Zuruf.
**Erfolg**: jeder Cue mit einer Taste, framegenau, auch nach Probenänderung.

| # | Schritt | Anforderung | Bewertung |
|---|---|---|---|
| 1 | Cue-Liste: jede Zeile setzt Inputs, Ebenen, Überblendung, Ton | AUT.14, AUT.7 | ✅ Cue-Listen mit bis zu 16 Aktionen je Cue |
| 2 | "GO" springt zur nächsten Zeile, auch rückwärts | AUT.8 | ✅ (manueller Modus) |
| 3 | Lichtpult löst Cues per OSC oder MIDI aus | AUT.1, AUT.4, AUT.13 | ✅ OSC (`/lmix/cue/go`) oder MIDI-Note auf einem Kurzbefehl mit `cue_go` |
| 4 | Videos mit In/Out-Punkt und Schleife | INP.10 | ✅ |
| 5 | Projektor 2 zeigt Kamera, Projektor 1 Zuspieler | OUT.3, SWI.10 | ✅ |
| 6 | Bild auf schräge Leinwand anpassen (Eckpunkte, Kantenblende) | — | ✗ kein Warping (vMix kann das auch nicht) |
| 7 | Ton der Zuspieler langsam ausblenden | AUD.14 | ✅ |

**Befunde**: B20 Cue-Liste mit Aktionen je Zeile, B21 Ausgangs-Warping (Kann),
B18 OSC.

---

## Show-Modus (P8–P10)

Personas für `LASTENHEFT-SHOW.md` (§9 dort). Statt einer Bewertung steht
je Schritt der Show-Meilenstein (S1–S3), der ihn abdeckt; Bewertungen
folgen mit dem ersten Durchlauf.

---

## P8 Spielleitung am Spieltisch

**Steckbrief**: Alex, 38, leitet eine Pen-&-Paper-Kampagne für eine
Spielerin in einem eingerichteten Spielraum. Technik: Projektor hinter der
Spielleitung, Lautsprecher vorn und einer hinter der Spielerin, Home
Assistant für Licht, Duft und Wärme, Stream Deck mit Companion. Drehbuch und
Notizen in Obsidian. Technisch versiert, aber wenig Zeit.
**Erfolg**: Während des Spiels nie auf einen Bildschirm schauen müssen; ein
Szenenwechsel ist ein Tastendruck; das Drehbuch ist die einzige Stelle, an
der vorbereitet wird; ein Notfall-Taster stellt den Raum sofort auf normal.

| # | Schritt | Anforderung | MS |
|---|---|---|---|
| 1 | Cues für eine Session im Drehbuch neben den Szenentext schreiben | IMP.1–3, IMP.8 | S1 |
| 2 | Drehbuch importieren, Fehler direkt mit Zeile sehen | IMP.4, IMP.6, SUI.5 | S1 |
| 3 | Szenenwechsel: Licht, Kulisse, Atmo, Musik als eine Gruppe mit Zeiten; alte Szene blendet von selbst aus | CUE.2–4, CUE.11, VIS.2–4, SND.1–8, EXT.4 | S1 |
| 4 | Eine Stimme kommt nur von hinten | SND.5, SND.10, SND.15 | S1 |
| 5 | Kulisse dunkler stellen, ohne Bild zu wechseln | VIS.7 | S1 |
| 6 | Regieanweisung („Maske ab“) beim Standby groß lesen | CUE.8, SUI.3 | S1 |
| 7 | GO, Standby und Restzeit auf dem Stream Deck | CTL.1–4 | S1 |
| 8 | Spielerin geht woanders hin: Sprung zur passenden Szene | RUN.2 | S1 |
| 9 | Kurz vor dem Spiel einen Cue im Drehbuch ändern, neu laden | IMP.5 | S1 |
| 10 | Notfall: Taster an der Wand, Raum sofort hell und still | SAF.1–5, SAF.7, CTL.5 | S1 |
| 11 | Spontaner Effekt (Donner, Glocke) ohne den Ablauf zu stören | RUN.12 | S2 |
| 12 | Effektstärke auf der Bühne folgt einem Spielwert | VAR.1, VIS.12 | S2 |
| 13 | Eine Stimme kommt langsam von hinten näher | OBJ.3–5 | S3 |

---

## P9 Tondesign an einer freien Bühne

**Steckbrief**: Sam, 29, Ton und Zuspiel an einem kleinen Theater, bisher
mit einem Mac-Showprogramm. Technik: Linux-Rechner, Audio-Interface mit 8
Ausgängen, 4 Lautsprecherpositionen, Projektor für Hintergründe, Lichtpult
mit OSC.
**Erfolg**: Vorstellung mit über 100 Cues fehlerfrei fahren; Proben-
änderungen in Minuten einpflegen; keine Aussetzer.

| # | Schritt | Anforderung | MS |
|---|---|---|---|
| 1 | Cues in der Oberfläche anlegen, umsortieren, umnummerieren | SUI.10 | S2 |
| 2 | Vier Lautsprecherpositionen als Zonen | SND.10 | S1 |
| 3 | Musik mit S-Kurve ausblenden, Ziel danach stoppen | SND.6, SND.8 | S1 |
| 4 | Lichtpult per OSC mitstarten | EXT.6 | S2 |
| 5 | Probe ohne Lichtpult (Ausgänge sperren) | RUN.9 | S2 |
| 6 | Einen Cue vorhören, ohne die Show zu bewegen | RUN.10 | S2 |
| 7 | Mitten im Stück anfangen, Atmo des Akts soll laufen | RUN.13, RUN.14 | S3 |
| 8 | Panik bei Zwischenfall im Saal | SAF.1 | S1 |
| 9 | Hall auf einem Zuspieler, Hallanteil per Fade | FX.1, FX.3 | S2 |
| 10 | Licht direkt über Art-Net statt Lichtpult | LGT.1, LGT.7, LGT.9 | S3 |
| 11 | Tanzszene läuft auf Timecode der Band | TC.1–4 | S3 |

---

## P10 Ausstellungs- und Erlebnistechnik

**Steckbrief**: Robin, 45, betreut Räume in einem Museum und einem
Escape-Room. Abläufe laufen unbeaufsichtigt in Schleife oder starten auf
Sensoren (über Home Assistant).
**Erfolg**: Wochenlanger Betrieb ohne Eingriff; Auslösung von außen; nach
Stromausfall sicherer Zustand.

| # | Schritt | Anforderung | MS |
|---|---|---|---|
| 1 | Home Assistant startet eine Cue-Liste per HTTP mit Schlüssel | CTL.1, CTL.5 | S1 |
| 2 | Ablauf mit Folgen läuft ohne Bedienung bis zum Ende | CUE.3, RUN.8 | S1 |
| 3 | Licht und Türen per HTTP aus dem Ablauf | EXT.1–4 | S1 |
| 4 | Nach Neustart nichts starten, bis ausgelöst wird | SAF.6 | S1 |
| 5 | Museum: beim Laden startet die Schleife von selbst | CTL.13 | S2 |
| 6 | Zufällige Geräuschkulisse ohne Wiederholung | CUE.6 | S3 |
| 7 | Dauerbetrieb über Wochen | SNF.3 (verlängert) | S2 |

---

## Befunde (Zusammenfassung)

| # | Befund | Personas | Umsetzung im Lastenheft |
|---|---|---|---|
| B1 | Einfacher Modus für Ungeübte | P1, P6 | UI.7 auf S (entschieden) |
| B2 | Textfolien/Präsentation (PDF, Liedtexte) | P1 | SRC.28 auf S (entschieden); neu GFX.21 Textfolien |
| B3 | Show-Vorlagen und Einrichtungsassistent | P1, P6 | neu UI.13 |
| B4 | Bühnenmonitor für Sprechende | P2 | neu OUT.17 |
| B5 | Bildschirm vom Notebook per Browser teilen | P2 | neu SRC.31; SRC.18 bleibt K (entschieden) |
| B6 | Dateinamen aus Daten/Zeitplan | P2, P6 | neu REC.9 |
| B7 | Mehrere Bedienplätze gleichzeitig | P2, P5 | neu OPS.2 |
| B8 | Dauerbetrieb mehrere Tage | P2 | NFA.7 erweitert |
| B9 | Einfache Wiederholung über Video-Verzögerung | P3 | SRC.19 bleibt L (entschieden) |
| B10 | Adaptive Bitrate | P3 | neu STR.10 |
| B11 | Globale Tastenkürzel | P4 | neu AUT.12 |
| B12 | Import von OBS-Szenen | P4 | neu SHW.10 (K) |
| B13 | AMD früher abnehmen | P4 | M5b wie geplant (entschieden) |
| B14 | Headless-Betrieb | P5 | neu OPS.1 |
| B15 | Monitoring-Schnittstelle | P5 | neu OPS.3 |
| B16 | Timecode | P5 | neu PER.9 |
| B17 | TSL UMD ausdrücklich | P5 | PER.1 präzisiert |
| B18 | OSC als Steuerweg | P5, P7 | neu AUT.13 |
| B19 | Zeitplan | P6 | neu OPS.4 |
| B20 | Cue-Liste mit Aktionen je Zeile | P7 | neu AUT.14 |
| B21 | Ausgangs-Warping, Kantenblende | P7 | neu OUT.18 (K) |

---

## Durchlauf 2: M2b Schritte 1–3 (2026-10-08, VM-Test + Schreibtisch)

Neu: `lmix-core` (headless Steuerprozess, API, Slot-Mischer über strom,
Show-Datei, Autosave). Geprüft mit `scripts/test-m2b-vm.sh` (CPU-Mischer,
Testbilder) und gegen die Szenarien.

| Persona | Schritt | Ergebnis |
|---|---|---|
| P1 Ehrenamt | Absturz während des Gottesdienstes, Neustart | ✅ letzte Show kommt aus der Autosave zurück, Mischer lief weiter (SHW.5, NFA.6) |
| P1 Ehrenamt | Show "Gottesdienst" öffnen | ✅ Show-Datei; ⚠ noch keine GUI dafür (Console spricht strom direkt) |
| P2 Konferenz | Zweiter Bedienplatz | ✅ Grundlage: API und WebSocket für beliebig viele Clients; ⚠ Rechte je Platz fehlen (OPS.2) |
| P3 Sport | Spielstand per Stream Deck | ⚠ Aktionen über API da; Titel fehlen (M7) |
| P5 Broadcast | Headless-Betrieb | ✅ `lmix-core` ohne GUI; ✅ systemd-Units, Show beim Start, `/metrics` (OPS.1, OPS.3) |
| P5 Broadcast | Steuerung durch Automation | ✅ Aktionen per HTTP, Katalog als JSON-Schema; ✅ Textzeilen über TCP mit Abo (API.5) |
| P7 Theater | Quelle tauschen während Vorstellung | ✅ Slot-Flow wird ersetzt, Mischer läuft weiter; ⚠ Bild ohne Aussetzer nur auf GPU prüfbar (H.3) |

**Befunde**: B22 Console muss Client von `lmix-core` werden (2b.2), bevor
Bediener davon etwas haben; B23 Ton fehlt in den Slots (nur Video gekoppelt).

---

## Durchlauf 3: M2b Schritt 4 (2026-10-08, VM-Test + Console auf Xvfb)

Neu: Console als Client von `lmix-core` (`--core`): Input-Leiste mit
Bildern und Tally, Klick = PVW, Doppelklick = Take, Tasten 1–9, vier
Übergangs-Buttons, FTB, Input hinzufügen, umbenennen, entfernen,
Show-Datei. Geprüft mit `CONSOLE_SHOT=… scripts/test-m2b-vm.sh`.

| Persona | Schritt | Ergebnis |
|---|---|---|
| P1 Ehrenamt | Kamera in Vorschau, dann auf Sendung | ✅ Klick, Doppelklick; Rahmen grün/rot wie gewohnt |
| P1 Ehrenamt | Show "Gottesdienst" öffnen | ⚠ Pfad eintippen, kein Dateidialog, keine Liste letzter Shows (B24) |
| P2 Konferenz | Zweiter Bedienplatz mit eigener Console | ✅ beide sehen denselben Zustand (WebSocket); ⚠ Rechte je Platz (OPS.2) |
| P3 Sport | Input "Kamera 2" in "Torkamera" umbenennen | ✅ Kachel-Menü |
| P4 Streamer | Webcam hinzufügen | ⚠ Geräte-ID eintippen, keine Geräteliste über `lmix-core` (B25) |
| P6 Hörsaal | Übergang von Fade auf Cut umstellen | ✅ nach Fix: Hinweis am Button, Rechtsklick (B26 behoben) |
| P7 Theater | Zuspieler während der Vorstellung austauschen | ✅ nach Fix: Kachel-Menü "Quelle ersetzen" (B27 behoben); Bild auf PGM läuft weiter (VM, CPU) |
| P5 Broadcast | Bild eines Inputs in eigenes Tool holen | ✅ `GET /api/pictures/inputs/{n}` |

**Befunde**: B24 Dateidialog und letzte Shows; B25 Geräteliste über
`lmix-core` (SRC.1); B26 Übergangs-Einstellung nicht auffindbar (behoben:
Hinweis); B27 Quelle ersetzen fehlte in der GUI (behoben). Nebenbei: der
Test fand einen echten Fehler (PGM schwarz bei Kopplung), siehe
`DECISIONS.md`.

**Nachtrag 2026-10-08**: B24 behoben (Dateidialog über xdg-portal, Liste der
letzten Shows aus `lmix-core`, für alle Bedienplätze gleich), B25 behoben
(Geräteliste `GET /api/devices`, Auswahl in der Console). Dazu Farbmarke und
Typ-Kennung je Kachel (`set_input_color`). P2 (zweiter Platz auf anderem
Rechner): Dialog zeigt die lokalen Dateien, `lmix-core` öffnet den Pfad auf
seinem Rechner; Hinweis am Button, echte Lösung mit Datei-Upload später.

---

## Durchlauf 4: M2b Schritt 5, Ton (2026-10-08, VM-Test + Console auf Xvfb)

Neu: Ton je Slot in einen Audio-Mischer; je Input an/aus ("M"), AFV,
Lautstärke; Pegel auf Kacheln und unter PROGRAM.

| Persona | Schritt | Ergebnis |
|---|---|---|
| P1 Ehrenamt | Kameraton nur hören, wenn die Kamera auf Sendung ist | ✅ AFV an der Kachel, blendet mit dem Übergang |
| P1 Ehrenamt | Zuspieler leiser machen | ⚠ Regler nur im Kachel-Menü, schwer zu finden (B28) |
| P6 Hörsaal | Mikrofon der Lehrkraft immer an | ⚠ geht nur, wenn das Mikrofon Ton eines Inputs ist; reine Audio-Inputs fehlen (B29) |
| P3 Sport | Kommentar-Mikrofon dauerhaft, Stadionton per AFV | ⚠ wie B29; AFV für Stadionkameras ✅ |
| P4 Streamer | Sehen, ob Ton ankommt | ✅ Pegel je Kachel und Programm |
| P5 Broadcast | Pegel in eigenes Monitoring | ✅ `GET /api/audio/levels`, WS `levels`; ⚠ nur Spitzenpegel, keine Lautheit (LUFS, AUD) |
| P7 Theater | Zuspieler-Ton mit dem Bild einblenden | ✅ AFV + Übergang (800 ms im Test) |

**Befunde**: B28 Lautstärke direkt an der Kachel bzw. Audio-Mischpult-
Ansicht (vMix-Audiomixer, M4); B29 reine Audio-Inputs (Mikrofon,
Line-In) als eigener Quellentyp (2b.3, AUD).

**Nachtrag PFL/AFL (2026-10-08)**: P5 Broadcast und P3 Sport können einen
stummen Kommentar-Input per PFL vorhören, bevor er auf Sendung geht ✅;
P7 Theater prüft per AFL, wie ein Zuspieler im Programm klingt ✅. ⚠ Der
Monitor ist nur auf der Engine-Maschine hörbar; ein Bedienplatz an einem
anderen Rechner hört ihn noch nicht (mit OUT, M3).

---

## Durchlauf 5: M2b Schritt 6 (2026-10-08, VM-Test + Console auf Xvfb)

Neu: Farbe, Bild, Playlist mit Transport, NDI, WHIP, Audio-Gerät;
Signalverlust halten/schwarz; Lautstärke an der Kachel; PFL/AFL.

| Persona | Schritt | Ergebnis |
|---|---|---|
| P1 Ehrenamt | Liedtext-Folie als Bild, Begrüßungsvideo als Playlist | ✅ Bild, Playlist mit Play/Pause an der Kachel |
| P1 Ehrenamt | Zuspieler leiser | ✅ Regler direkt an der Kachel (B28 behoben) |
| P6 Hörsaal | Mikrofon der Lehrkraft dauerhaft | ✅ Audio-Input (Mikrofon), Ton an, kein AFV (B29 behoben); ⚠ Gerät nur auf Hardware prüfbar |
| P4 Streamer | Gast per Browser (WHIP) | ✅ WHIP-Input; ⚠ Link zum Teilen fehlt in der Console (B30) |
| P5 Broadcast | Kamera fällt aus | ✅ je Input "letztes Bild halten" oder "schwarz" |
| P7 Theater | Zuspieler pausiert, Bild soll stehen bleiben | ✅ Standard "halten" |
| P3 Sport | NDI-Kamera eines zweiten Rechners | ✅ NDI-Input und Geräteliste; ⚠ nur mit NDI-SDK (H.14) |

**Befunde**: B30 WHIP: Console soll die Ingest-Adresse anzeigen und
kopieren lassen. Sonst keine neuen Lücken für M2b.

**Nachtrag B30 (2026-10-08)**: behoben. WHIP-Inputs tragen ihre Links
(`ingest.whip_url` für OBS/Encoder, `ingest.browser_url` für Gäste im
Browser); die Console zeigt sie im Kachel-Menü "Send to this input" mit
Kopierknopf. Die Adresse, unter der Sender die Engine erreichen, setzt
`--public-url` (Standard: die `--strom`-Adresse).

---

## Durchlauf 6: M3 Schritt 1, Ausgänge (2026-10-08, VM-Test + Console)

| Persona | Schritt | Ergebnis |
|---|---|---|
| P1 Ehrenamt | Gottesdienst streamen und aufnehmen | ✅ zwei Knöpfe unten, Laufzeit sichtbar; ⚠ RTMP (YouTube) fehlt, nur SRT (B31) |
| P2 Konferenz | Aufnahme je Raum in eigenen Ordner | ✅ Ordner je Aufnahme-Ausgang |
| P4 Streamer | Stream bricht ab, merkt es sofort | ✅ Ausgang wird orange mit Meldung; ⚠ keine Bitrate/Drops (B32) |
| P5 Broadcast | Steuerung neu gestartet während Sendung | ✅ Stream und Aufnahme laufen weiter und werden übernommen |
| P6 Hörsaal | Aufnahme als MP4 für das Lernportal | ✅ MP4, sauber abgeschlossen beim Stopp |
| P7 Theater | Programm per NDI an die Projektion | ✅ NDI-Ausgang; ⚠ nur mit NDI-SDK (H.19) |

**Befunde**: B31 RTMP-Ausgang für YouTube/Twitch (strom #771 abwarten
oder eigener Block); B32 Bitrate und verlorene Pakete je Ausgang anzeigen.

**Nachtrag B32 (2026-10-08)**: behoben für SRT. Der laufende Ausgang zeigt
die Senderate oder „no receiver“, der Tooltip verlorene und verworfene
Pakete und die RTT (jede Sekunde aus strom).

---

## Durchlauf 7: M3 Schritte 2–4, ISO, Bildschirm, Ausfälle (2026-10-08, VM-Test + Console)

| Persona | Schritt | Ergebnis |
|---|---|---|
| P2 Konferenz | Jede Kamera zusätzlich einzeln aufnehmen | ✅ Ausgang mit Quelle „Input“ je Kamera (MultiCorder) |
| P4 Streamer | Leitung wird schwach, bevor der Stream abbricht | ✅ Rate und verlorene Pakete am Knopf; bricht er doch ab: „Fehler“, Neustart von selbst |
| P5 Broadcast | Kamera fällt mitten in der Blende aus | ✅ Input „offline“, PGM hält das letzte Bild, Kamera kommt von selbst zurück; ⚠ in der VM teils ein schwarzer Frame beim Ausfall (H.21) |
| P5 Broadcast | Verzögerung Quelle → Programm prüfen | ✅ `GET /api/latency` (VM 116–119 ms Median, CPU); ⚠ keine Anzeige in der Console |
| P6 Hörsaal | Programm auf den Beamer | ✅ Ausgang „Fullscreen“ oder DRM-Anschluss; ⚠ Bildschirmwahl unter Wayland nur per Fensterregel (H.20) |
| P7 Theater | Kontrollbild einer Kamera im Regieraum | ✅ Bildschirm-Ausgang mit Quelle „Input“ (Fenster) |

**Befunde**: B33 Latenz in der Console anzeigen (Messknopf, Median/p95);
B34 SRT-Kamera als Input in strom unzuverlässig (H.23, strom-Befund).

**Nachtrag B33 (2026-10-08)**: behoben. Knopf „Latency“ in der
Werkzeugleiste der Console misst 5 s und zeigt Median und p95 (PGM).

## Durchlauf 8: M7 Teil A, Titel ohne Render-Engine (2026-10-11, Browser-Test + Console auf Xvfb)

Titel erscheinen noch nicht im Programm (GFX.2 offen); geprüft wurde, was
der Operator tut und was die Grafikseite daraus macht.

| Persona | Schritt | Ergebnis |
|---|---|---|
| P1 Kirche | Liedtexte Strophe für Strophe weiterschalten | ⚠ Datenquelle mit einer Strophe je Zeile und „Weiter“ geht (Bauchbinde, Feld an Spalte); eigene Textfolien-Vorlage (GFX.21) fehlt |
| P2 Konferenz | Sprecher aus der Tagesordnung (CSV) nacheinander einblenden | ✅ CSV als Datenquelle, Name+Funktion an Spalten gebunden, „Weiter“ wählt die nächste Zeile; geänderte Datei kommt von selbst |
| P3 Fußball | Spielstand mit Teamnamen, Tor per Taste | ✅ Vorlage Spielstand; Tor als Kurzbefehl mit `title_update` (Stream Deck über API); ⚠ der Kurzbefehl setzt eine feste Zahl, „+1“ gibt es nicht |
| P3 Fußball | Spieluhr, Halbzeit stoppt | ✅ Countdown aufwärts, `pause`/`start` als Knöpfe im Titel-Dialog; ⚠ eine neu geladene Grafikseite beginnt die Uhr von vorn |
| P4 Streamer | Eigene Grafik im gewohnten Web-Werkzeug bauen | ✅ Gerüst kopieren, im Browser mit Vorschauleiste testen, Datei speichern → lmix lädt neu |
| P5 Broadcast | Vorhandene CasparCG-Vorlagen weiter nutzen | ✅ einzelne `.html` mit XML-Daten im Vorlagenordner, `update`/`play`/`stop` und eigene Funktionen |
| P7 Theater | Countdown bis Vorstellungsbeginn, bei 0 Saallicht-Cue | ⚠ Countdown bis Uhrzeit meldet `zero`, löst aber noch keine Aktion aus |

**Befunde**: B35 Zahl in einem Feld per Aktion erhöhen (Spielstand +1);
B36 Auslöser auf Titelmeldungen (`zero`, `done`); B37 Uhr/Countdown nach
Neuladen der Grafikseite weiterlaufen lassen statt neu zu beginnen.

**Nachtrag B36 (2026-10-11)**: behoben. Ein Grafikkanal hat Auslöser auf
Meldungen seiner Titel (`zero`, `done`, wahlweise je Ebene); P7s
Countdown bis Vorstellungsbeginn kann bei 0 den Saallicht-Cue fahren.
**Nachtrag B35 (2026-10-11)**: behoben. `title_add` zählt ein Feld hoch
(Spielstand +1 auf einer Taste); P1 bekommt die Vorlage „Text slides“
(Strophen mit Weiter/Zurück, Layout fürs ganze Bild für den Beamer).
**Nachtrag B37 (2026-10-11)**: behoben. Eine Grafikseite, die lädt,
während ein Titel läuft, lässt Countdown und Spieluhr dort weiterlaufen
(nur eine Pause davor geht verloren).

## Durchlauf 9: M9 Anfang ohne GPU (2026-10-12, Console auf Xvfb, Tests)

| Persona | Schritt | Ergebnis |
|---|---|---|
| P1 Kirche | Drei PTZ-Kameras über NDI/IP, Positionen „Kanzel“, „Altar“, „Band“ | ◐ VISCA über IP: Positionen 1–8 speichern und anfahren, als Auslöser „geht in die Vorschau“; ⚠ Positionen als eigene virtuelle Inputs (PER.3) fehlen, NDI-PTZ fehlt |
| P1 Kirche | Wenig Knöpfe, keine Angst vor Fehlbedienung | ✅ einfacher Modus (nur Umschalten, Overlays, FTB, Ausgänge, Sperre); Rückfrage vor dem Stoppen des Streams |
| P2 Konferenz | Show auf dem Laptop vorbereiten, beim Kunden öffnen | ✅ Show-Paket mit Clips, Datenquellen und eigenen Titeln, Import in einen Ordner |
| P3 Fußball | Stream Deck: Taste wählt Kamera, „Cut“-Taste schneidet sie | ✅ dynamische Inputs (`dynamic1`) |
| P4 Streamer | Clip im Programm anhalten, neu starten | ✅ Transportleiste unter dem Monitor; ⚠ keine Positionsanzeige |
| P5 Broadcast | Tally an Multiviewer und Kamera-Lampen | ✅ TSL UMD 5.0/3.1 per UDP; ⚠ TSL über TCP (DLE/STX) fehlt; an echter Hardware ungeprüft |
| P5 Broadcast | Beim Booten Stream und Aufnahme von selbst | ✅ `--start-outputs` (laufende werden nicht neu gestartet) |
| P7 Theater | Alle Einstellungen eines Inputs an einer Stelle | ◐ Einstellungen in Reitern; Key, Effekte, Position, Ebenen fehlen (Engine) |

**Befunde**: B38 PTZ-Positionen als virtuelle Inputs mit Standbild (PER.3);
B39 Positionsanzeige und Springen im Clip (UI.5); B40 TSL über TCP.

## Durchlauf 10: Show-Modus S1 ohne Engine (2026-10-16, Tests, Console auf Xvfb)

Stand: Stufen 1, 4–7 und der Drehbuch-Import (PR #38–#47); Klang- und
Bild-Cues (Stufen 2, 3) fehlen, sie warten auf S-E.3.

| Persona | Schritt | Ergebnis |
|---|---|---|
| P8 Spieltisch | 1 Cues neben dem Szenentext im Drehbuch | ✅ `lmix-cue`-Blöcke in Obsidian, Überschriften werden Szenenmarken; Format per `lmix-script schema` |
| P8 Spieltisch | 2 Importieren, Fehler mit Zeile | ✅ `lmix-script check/load`: Datei und Zeile, doppelte Nummern an beiden Stellen; Warnliste in der Show-Ansicht |
| P8 Spieltisch | 3 Szenenwechsel als Gruppe mit Zeiten | ◐ Zeitleisten-Gruppe, Vorwartezeiten, „andere stoppen“, Licht über Home Assistant; ⚠ Kulisse und Atmo fehlen (Stufen 2/3) |
| P8 Spieltisch | 4, 5 Stimme nur hinten, Kulisse dunkler | – Zonen und Bühnen (Stufen 2/3) |
| P8 Spieltisch | 6 Regieanweisung beim Standby groß | ✅ Notiz des Standby-Cues unter dem Namen, Notiz-Cues aus Überschriften |
| P8 Spieltisch | 7 GO, Standby und Restzeit auf dem Stream Deck | ✅ GO per OSC/HTTP, Standby-Name und Restzeit über einen festen OSC-Abonnenten; ⚠ Abonnent und Ziel nur per Aktion/JSON einzurichten, keine Oberfläche (B43) |
| P8 Spieltisch | 8 Sprung zur passenden Szene | ✅ `cue_standby` auf Nummer, auch per Companion |
| P8 Spieltisch | 9 Cue kurz vorher ändern, neu laden | ✅ `--watch`: Standby bleibt auf seinem Cue, laufende Cues laufen weiter |
| P8 Spieltisch | 10 Notfall-Taster | ◐ `--open-panic` ohne Schlüssel, Notfall-Liste schaltet Raumlicht per Home Assistant; ⚠ „still“ erst mit Klang-Cues |
| P9 Tondesign | 1 Cues in der Oberfläche anlegen | ⚠ Cue-Dialog nur für Aktions-Cues (SUI.10, S2) |
| P9 Tondesign | 2, 3 Zonen, Fade mit S-Kurve | – Stufe 2 |
| P9 Tondesign | 8 Panik bei Zwischenfall | ◐ alles hält an, Escape in der Show-Ansicht; Ausblenden mit Stufe 2 |
| P10 Ausstellung | 1 Home Assistant startet eine Liste per HTTP mit Schlüssel | ✅ Schlüssel mit Recht `control` (`cue_go` mit Liste); Bearbeiten bleibt gesperrt |
| P10 Ausstellung | 2 Ablauf mit Folgen ohne Bedienung | ◐ Folgen ohne Drift; Zeitgenauigkeit in `/metrics`, frei 1 h: spätestens 5,2 ms; unter Last bis 146 ms (RUN.8 offen) |
| P10 Ausstellung | 3 Licht und Türen per HTTP | ✅ Ausgabeziele, Geheimnis nur in den Rechner-Einstellungen; Ergebnis als Ereignis |
| P10 Ausstellung | 4 Nach Neustart nichts starten | ✅ nichts läuft, Standby wie vorher |
| P7 Theater-Video | Zuspieler nach Ablauf: Clip auf Programm, danach der nächste | ◐ Aktions-Cues schalten Inputs und Clips, mit Zeiten und Folgen; ⚠ ein Aktions-Cue endet sofort, „Folge nach Ende“ kann nicht auf das Clip-Ende warten (B45) |

**Befunde**: B41 Klang- und Bild-Cues, Zonen, Bühnen fehlen (Stufen 2/3,
nach S-E.3); B42 Cues anderer Arten in der Oberfläche anlegen (SUI.10,
S2); B43 Oberfläche für Ausgabeziele und OSC-Abonnenten (behoben am selben
Abend: „Ziele…“ in der Show-Ansicht); B44 die Show kennt
ihren Drehbuch-Ordner nicht (SSH.2): nach einem Neustart `lmix-script load`
von Hand (behoben am selben Abend: „Drehbuch…“, DECISIONS); B45 Aktions-Cue mit Clip: Ende des Clips als Dauer (am selben Abend:
`duration_ms` an Aktions-Cues, von Hand; die Länge vom Clip selbst kommt mit
VIS.2).

Nachtrag 2026-10-17 (RUN.6): P8 Schritt 7 und 10, ein festgehaltener oder
prellender Stream-Deck- bzw. MIDI-Taster gibt mit `set_go_rearm` `release`
kein zweites GO, bis er losgelassen ist (Companion: Loslassen als
`/lmix/cue/release`); die Leertaste bleibt daneben bedienbar. ✅ in Tests.

## Durchlauf 11: Funktionen vom 17.10. (VM-Test mit strom, Console auf Xvfb, Tests)

| Persona | Schritt | Ergebnis |
|---|---|---|
| P1 Kirche | Liedtext, Name und Logo gleichzeitig über dem Bild | ✅ acht Overlay-Kanäle (OVL.1); ⚠ die Overlay-Leiste in der Übergangsspalte ist mit acht Knöpfen eng |
| P2 Konferenz | Stream zu YouTube und zum Kunden-Server zugleich starten, nach der Session beide stoppen | ✅ „Alle Streams starten/stoppen“ (STR.1), fragt vor dem Stoppen |
| P2 Konferenz | Aufnahme platzsparend für die Nachbearbeitung | ✅ H.265 je Aufnahme (STR.3); ⚠ AV1 fehlt (strom-Recorder) |
| P3 Fußball | Pausen-Clip bleibt am Ende stehen, statt von vorn zu laufen | ✅ „Am Ende: auf dem letzten Bild stehen bleiben“ (INP.10), Clip-Ende-Auslöser feuert trotzdem |
| P4 Streamerin | Hochkant-Stream für Shorts, eigene Show dafür | ✅ „Neu“ fragt nach dem Format (SHW.3), 1080 × 1920 |
| P4 Streamerin | Mit der T-Bar langsam von der Kamera in den Clip, Ton gleitet mit | ✅ Ton mit „folgt Bild“ blendet mit der T-Bar (SWI.5) |
| P5 Broadcast | Plattform verlangt CBR und 2-s-Keyframes | ✅ Bitratenart und Keyframe-Abstand je Ausgang (STR.3) |
| P5 Broadcast | Multiview wie gewohnt: Program links | ✅ Program links/rechts, Pegel an/aus (OUT.10); ⚠ Kachelzahl und zweite Multiview fehlen (strom) |
| P5 Broadcast | Eine hängende Engine darf die Steuerung nicht einfrieren | ✅ jeder Engine-Aufruf mit 60 s Zeitlimit (B46 behoben) |
| P5 Broadcast | Companion zeigt Restzeit des Clips auf der Taste | ✅ Abspielstand im Zustand (API.4) neben dem Ereignis `position` |
| P6 Hochschule | In-Ear-Mixe für fünf Vortragende | ✅ bis zu 16 Busse frei anlegen, je Bus vor oder nach den Fadern (AUD.2); ⚠ Bus in den Master und Bus auf ein Gerät fehlen |
| P7 Theater | Box im Layout nur für eine Szene zeigen, ohne das Layout neu zu bauen | ✅ „Sichtbar“ je Box, `show_box` für Kurzbefehle (LAY.2) |
| P2 Konferenz | Im Interview groß und klein tauschen, sobald der Gast spricht, auch auf Sendung | ✅ `swap_boxes` als Kurzbefehl, „Boxen tauschen“ im Rechtsklick-Menü des Layouts (LAY.7) |
| P3 Fußball | Im Layout die zweite Kamera gegen die Torkamera wechseln, ohne das Layout neu zu bauen | ✅ `set_box_input` (LAY.7); ⚠ ohne Animation |

**Befunde**: B46 lmix-core hing einmal 37 min, weil ein Engine-Aufruf
ohne Zeitlimit unter dem Switcher-Lock wartete (behoben: #80; der VM-Check
sichert bei einem Hänger die Threads); B47 seltener Rest eines gestoppten
Slot-Flows in strom (#261); B48 Overlay-Leiste mit acht Kanälen eng
(eine Reihe; zwei Reihen passen nicht in die Spaltenhöhe).
