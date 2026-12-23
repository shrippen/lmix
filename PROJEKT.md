# Projekt: vMix- und QLab-Alternative für Linux als native Desktop-App

## Kontext
Ziel: eine native Linux-Desktop-App `lmix` über einem gemeinsamen `lmix-core`, mit
Seiten, zwischen denen eine Leiste am Fuß des Fensters umschaltet (wie Resolve):
- **Mix**: Software-Vision-Mixer (PGM/PVW-Schalter) ca. auf vMix-Niveau
  (`docs/LASTENHEFT.md`).
- **Show**: Ablauf nach Drehbuch, vorbereitete Cue-Folge mit GO, Vorbild QLab 5
  (`docs/LASTENHEFT-SHOW.md`; Theater, Ausstellung, Spieltisch).
- **Audio**, **Outputs**, **Setup**; später **Light** (Lichtpult mit Effekten, #269).
- Daneben **lmix tools** (eigenes Repo `../lmix-tools`): Werkzeuge für NDI und
  OMT nach dem Vorbild der NDI Tools; gemeinsamer Code (OMT-Element, Quellen,
  Videofläche) entsteht dort und wird hier genutzt (dort Lastenheft §6.3).

Alle Seiten teilen Engine, Inputs, Ausgänge, Ton, Aktionskatalog, Auslöser, APIs
und Show-Datei. Medienkern = Strom (Eyevinn, Rust + GStreamer,
Lizenz MIT oder Apache-2.0, https://github.com/Eyevinn/strom).

Projektebene: Früh-Prototyp aus Mache, der aber auf echtes Produkt hinausläuft.
Kommuniziere auf Deutsch, Code/Commits auf Englisch.

## Feststehende Entscheidungen (nicht neu verhandeln, nicht "alternativ bewerten")
1. Basis = STROM-Workspace (Crate: strom, strom-frontend, strom-types, strom-mcp-server).
2. Open Live (Eyevinn open-live / open-live-studio) wird NICHT verwendet: kein Node/TS,
   keine CouchDB, kein K8s. Dieses Repo ignorieren vollständig.
3. GUI = NATIV (kein Web-Interface als Produktziel). Shell = Qt Quick/Kirigami über
   cxx-qt (Entscheidung User 2026-10-09, docs/GUI-SHELL.md); die egui-Console ist seit
   2026-10-09 entfernt (Selbsttest jetzt `workspace/selftest`).
4. Prozessmodell (hart): strom läuft als eigenständiger Headless-Server auf
   127.0.0.1; GUI = separater Prozess; Kommunikation ausschliesslich über
   REST + WebSocket, Typen aus strom-types. NICHTS in-Process: kein Linken des
   Server-Crates in die GUI, keine GUI-Logik in Server-Crate, keine gemeinsamen
   globalen Zustände. GUI-Crash darf die Engine nie mitnehmen.
5. OMT (openmediatransport) als Input: entweder (a) ein OmtBlock in der Strom-
   Block-Registry (Rust + C-FFI gegen die libomt-C-API) oder (b) ein externes
   Adapter-Repo (omtpw-bridge: OMT-Receive → NDI- oder SRT-Out → bestehender
   NDI/SRT-Block). Entschieden für (a) am 15.9. (docs/DECISIONS.md); offen: #266.
   HARD CONSTRAINT: Das OMT-Protokoll wird NICHT neu implementiert, immer gegen libomt.
6. Lizenzkompatibilität: Projekt muss MIT-kompatibel bleiben (kommerzielle Nutzung
   möglich). Kein GPL-Code (weder 2 noch 3) in das Repo. Jede neue Abhängigkeit
   prifen, Lizenz in der Commit-Meldung dokumentieren.
7. Ein Kern, eine Oberfläche mit Seiten (User 2026-10-23, Konzept A,
   DECISIONS): ein Programm `lmix`, Seiten Mix, Show, Audio, Outputs,
   Setup (später Light), Leiste am Fuß; ein Seitenwechsel hält nichts an. Neue
   Pulte kommen als Seite, nicht als eigenes Programm oder Plugin. Mehrere
   Oberflächen greifen parallel auf `lmix-core` zu, auch übers Netz (Arbeitsplätze
   mit Profil; Bild im Netz über strom-Ausgänge wie WHEP/SRT). Der Ablauf (Cue-Listen,
   Standby, Zeiten, Panik) läuft in `lmix-core`, nicht in der Oberfläche; ein
   Console-Absturz hält keinen Cue an. Die Show nennt nur logische Namen (Zone,
   Bühne, Ausgabeziel); Geräte, Adressen und Geheimnisse liegen in den
   Rechner-Einstellungen. Show und Mischer laufen je allein; eine Bühne kann Input im
   Mischer sein (gemischte Theatershow). Entscheidungen S-E.1–12 in
   `LASTENHEFT-SHOW.md` §6 (User 2026-10-16); S-E.3 (Klang-Cues intern) ist offen
   und wird vor S1 Stufe 2 mit Messungen erneut vorgelegt.
8. Clean Room: Vorbild-Verhalten nur aus öffentlichen Handbüchern, für vMix nach
   CR.1–8 (`LASTENHEFT.md`), für QLab nach SCR.1–4 (`LASTENHEFT-SHOW.md` §0: nur das
   QLab-5-Handbuch, eigene Worte und Namen, kein „QLab“ und keine QLab-Formate
   oder -Icons in Oberfläche und Dateien). Neue Anforderung → Quelle in
   `LASTENHEFT-SHOW-QUELLEN.md` bzw. `LASTENHEFT-QUELLEN.md` eintragen.

## Repo-Struktur
Der Soll-Aufbau (Bausteine, Schichten, wo Neues hingehört) steht in `ARCHITECTURE.md`.

## Arbeitsregeln
- Der Code ist die Quelle der Wahrheit (die Grundregel des Strom-Projekts selbst):
  Vor JEDEM Ändern eines Moduls: bestehende Module, Tests und das Block-Registry-
  Pattern lesen und im Commit auf die Verwiesen werden.
- API-Kontrakt-first: Neue/veränderte API-Flächen zuerst in strom-types, dann Server,
  dann Client.
- Commits: klein, thematisch, 1 Feature = 1 Commit-Stack. Nie Mega-Diffs.
- Unser Diff gegen strom/ halten = minimal: alles was nur kann, gehört in
  lmix-core/, console-qt/ oder einen OmtBlock. Nur wenn ein Feature ohne Server-Änderung
  nicht machbar ist: Server-Änderung, und dann ein eigener, sauberer, upstream-
  tauglicher Commit dafür (mit Begründung im Commit, PR-fähig).
- Jede Änderung an strom geht auch nach upstream (Eyevinn/strom; User 2026-10-29).
  `dev` ist ein Zwischenstand, kein dauerhafter Fork. Für jedes Thema auf `dev` gibt
  es ein Issue oder einen PR bei Eyevinn, außer der User hat es ausdrücklich als
  lmix-eigen entschieden (dann mit Grund im Verzeichnis unten).
  - Wie: Upstream zieht laut seiner `CLAUDE.md` ein gutes Issue (Fehler, Richtung,
    Testfall) einem PR vor. Darum große Features und alles mit einer Entscheidung
    für die Maintainer zuerst als Issue, kleine Fehlerbehebungen gleich als PR.
    Es gelten upstreams Regeln: `CLAUDE.md`/`AGENTS.md` im strom-Repo, Englisch,
    keine internen Hostnamen oder Adressen, der PR-Text nach
    `.github/PULL_REQUEST_TEMPLATE.md` mit Belegen und gelaufenen Tests.
  - Neue strom-Arbeit beginnt auf einem Branch von upstream `main` (nicht von `dev`)
    und kommt per Merge auf `dev`; so bleibt der Branch upstream-tauglich.
  - Weg: Branch nach Gitea pushen (Remote `gitea`), Gitea spiegelt nach
    github.com/shrippen/strom, von dort der PR an Eyevinn/strom per `gh pr create`
    (Ausnahme von „GitHub nur zum Nachsehen“). Issues, PRs und Kommentare bei
    Eyevinn erst nach Freigabe durch den User einreichen; Text vorher zeigen.
  - Verzeichnis: `docs/upstream/STROM.md` führt jedes Thema auf `dev` mit Stand
    (offen, Issue #, PR #, gemergt, lmix-eigen mit Grund). Ist es upstream gemergt,
    beim nächsten Abgleich upstreams Fassung übernehmen und den eigenen Stand
    streichen.
- Persona-Durchläufe (`docs/PERSONAS.md`, `docs/LASTENHEFT.md` §9): jede neue
  oder geänderte Funktion gegen die betroffenen Personas prüfen; jede
  Meilenstein-Abnahme spielt mindestens 5 Personas durch, Befunde in PERSONAS.md.
  Show-Modus: P8–P10 zusammen mit P7 (`LASTENHEFT-SHOW.md` §9).
- Alle Meilensteine enden in einem lauffähigen, vom User abnahmefähigen Zustand
  mit dokumentierten Akzeptanzbefehlen. Nach jeder Meile: STOPP und auf User-
  Freigabe warten.
- Logge alle signifikanten Entscheidungen in docs/DECISIONS.md (Kontext, entgegengesetzte
  Optionen, Entscheidung, mit Datum).

## Exkludierte Ziele (explizit NICHT in diesem Scope)
- Open Live, Node/TS, CouchDB, Kubernetes, Web-UI als Haupt-GUI
  (Web-Fernbedienung ist erlaubt, `docs/LASTENHEFT.md` E.1)
- Windows/macOS
- XAML-Titel-Engine, OBS-Plugin-Ökosystem
- Show-Modus: Import von QLab-Dateien, Skript-Cues, gleichzeitiges Bearbeiten an
  mehreren Rechnern, Tonhöhe/Abspielrate (`LASTENHEFT-SHOW.md` §5)
- GPU-FX-Neuentwicklung jenseits des Bestehenden
- Aufgehoben 2026-10-08 (E.1): Control-Surfaces und 4K sind wieder im Scope

## Pläne und Stand
Pläne, Meilensteine und offene Punkte stehen in den Issues auf Gitea; Abnahmen des Show-Modus in
`docs/LASTENHEFT-SHOW.md` §7.
