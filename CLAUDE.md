# CLAUDE.md

> **Abgelöst am 30.11.2026:** Die Dokumentenablage ist jetzt der Bereich „Dokumente“ im ERP-System. Diese App wird nicht mehr weiterentwickelt; der ERP-Server (`erp-system/server/server.pl`) kopiert ihre Daten beim Start einmalig ins ERP-System.
 – Dokumente

Hinweise für Claude Code. Diese Datei liegt im Repo, damit sie auf jedem Mac gilt.

## Dokumente

- **Zweck:** kleine Ablage für **allgemeine** Dokumente (keine privaten), die **nicht** zum Geschäft, zu den Geschäftszweigen oder zu den Finanzen gehören (die liegen im ERP-System). Bewusst minimal wie eine „Paperless lite“ – keine Texterkennung, keine Ordnerstruktur, keine Benutzerverwaltung.
- **Aufbau:** reines HTML/CSS/JS ohne Build – `index.html`, `app.css`, `app.js`, `icon.svg`, Schriften lokal in `fonts/`. Läuft nur über das App-Portal (Kachel „Dokumente“, Ordner `dokumente`).
- **Speicher (Portal):** Angaben in `/api/kv/dokumente/docs/<id>` (Titel, Datum, `contactId` = Absender, `tagIds` = Tags, Notiz, Datei-Infos, `inbox`), Tags in `/api/kv/dokumente/tags/<id>` (Name, Farbe), Kontakte in `/api/kv/dokumente/contacts/<id>` (Name, Ansprechpartner, Anschrift, Telefon, E-Mail, Notiz – eigene Liste, getrennt vom ERP-System), Dateien in `/api/blob/dokumente/<id>` (höchstens 20 MB, Original unverändert). Die Dokument-ID ist die Datei-ID. Auf dem Server: `dokumente/data/db/docs.json` und `dokumente/data/blobs/`; im Container `/data/dokumente` (Datenordner auf dem NAS, mit Hyper Backup sichern). `data/` ist nicht im Git.
- **Kontakte:** Reiter „Kontakte“ (Suche, anlegen, bearbeiten, löschen – Dokumente behalten, Absender wird entfernt). Im Dokument wird der Absender aus den Kontakten gewählt; ein neuer Name legt beim Speichern automatisch einen Kontakt an (Vergleich ohne Groß/klein und doppelte Leerzeichen). Frühere Freitext-Absender (`correspondent`) werden beim Laden einmalig übernommen.
- **Tags** (bis 19.11.2026 „Schlagwörter“): Reiter „Tags“ zum Vordefinieren mit Farbe (Palette `PALETTE` in `app.js`, Schriftfarbe automatisch hell/dunkel nach Kontrast); im Dokument antippen oder neu anlegen; Umbenennen wirkt überall, Löschen entfernt den Tag aus den Dokumenten. Alte Schlagwörter als Text (`tags`) werden beim Laden einmalig in Tags übernommen.
- **Bedienung:** Hochladen per Knopf oder Ziehen ins Fenster → landet im **Eingang**; „Speichern & aus Eingang“ ordnet es ein. Suche über alle Angaben und den Dateinamen (Taste `/`), Filter nach Tag, Absender, Jahr; Vorschau für PDF, Bilder, Text.
- **Gestaltung:** wie das ERP-System (Dunkelgrün, Creme, Kupfer, Archivo/Inter).
- **Testen:** über das lokale Portal (`http://localhost:8080/dokumente/`); Testdokumente danach in der App löschen.

## Gemeinsame Regeln (gelten für alle fünf Repos)

**Projekt:** BALANDURB – seit 23.11.2026 als **GbR** geplant (Marc Balczynski und Bianca Urban GbR, zwei Gesellschafter, Sitz Herne, ohne Eintragung ins Handels- oder Gesellschaftsregister; bis 22.11.2026 Einzelunternehmen), Kleinunternehmer (§ 19 UStG), Gewerbebeginn 01.01.2027, für beide Gesellschafter nebenberuflich, keine GmbH (daher EÜR der GbR mit Gewinnverteilung, keine Bilanz). Geschäftszweige = Business Units (seit 23.11.2026): **BU 1** Balandurb – Art, Design and Model Making (balandurb.de), **BU 2** Modellbau-Balandurb – Modellbau und Modelleisenbahn (modellbau-balandurb.de), **BU 3** Watchdog-IT – IT-Consulting (watchdog-it.de); Inhaberin jeweils die GbR. Bis 17.11.2026 hieß das Unternehmen BiaMar.

Die fünf privaten Repos liegen nebeneinander in `~/repository` (auf jedem Mac derselbe Pfad):
- `erp-system` – **ERP-System** (bis 19.11.2026 „Management-App“, Ordner/Repo `management-app`): Verkauf, Einkauf, Finanzen, EÜR, DATEV …, Browser-App mit SQLite (sql.js) **mit eigenem Server** (`server/`, Perl) unter `/`; Docker-Image für das NAS in `server/docker/`
- `portal` – **abgelöst (01.12.2026)**: das frühere App-Portal (Startseite mit Kacheln und Perl-Server). Der Server ist jetzt `erp-system/server/`; das Repo wird nicht mehr weiterentwickelt
- `gruendung` – Gründungskonzept (eine HTML-Seite; seit 01.12.2026 nicht mehr im Server, nur als Datei bzw. PDF in `~/repository/exports/`)
- `website` – Landingpage www.balandurb.de (HTML/CSS, Hosting bei Strato, Vorschau `python3 -m http.server 8091 --bind 127.0.0.1` im Ordner)
- `dokumente` – **abgelöst (30.11.2026)**: die Ablage für allgemeine Unterlagen ist jetzt der Bereich **Dokumente** im ERP-System (`erp-system/js/modules/dokumente.js`, Speicher `/api/kv/erp-system/dok-*`, `/api/blob/erp-system`); das Repo bleibt nur als Quelle der einmaligen Datenübernahme (`erp-system/server/server.pl`, `integrate_dokumente`)

**Offene Erinnerungen** (beim Start einer Sitzung ansprechen, bis erledigt – dann hier löschen)
- **Anderer Mac auf Token umstellen** (eingetragen 19.11.2026): Der zweite Mac meldet sich bei GitHub bisher über die Browser-Anmeldung von `gh` an. Er soll – wie dieser Mac – ein **Fine-grained Personal Access Token** nutzen: nur die fünf Repos (`erp-system`, `portal`, `gruendung`, `website`, `dokumente`), Rechte „Contents: Read and write“, im macOS-Schlüsselbund gespeichert. Den Token erstellt und gibt der Nutzer selbst ein. Danach `gh auth logout` bzw. die alte Anmeldung entfernen und mit `git pull`/`git push` in allen fünf Repos prüfen.

- **Umbenennung ERP-System auf dem anderen Mac** (eingetragen 19.11.2026): Ordner `~/repository/management-app` in `~/repository/erp-system` umbenennen und dort `git remote set-url origin https://github.com/marcbalczynski/erp-system.git` ausführen; danach `git pull`. Den Fine-grained Token prüfen (Repo heißt jetzt `erp-system`).

**Arbeitsweise**
- Immer auf **Deutsch** antworten – auch Rückfragen, Zusammenfassungen und Statusmeldungen. Code-Kommentare und Commit-Nachrichten sind deutsch.
- **Firmendaten nicht in App oder Code** (Name, Anschrift, Steuernummer, Bank …): Noch ist nichts endgültig. In Konzepttexten Platzhalter wie `[Vorname Nachname]` verwenden. Ausnahmen auf Wunsch des Nutzers: Impressum/Datenschutz der Website und der Name der GbR in der Kopfzeile des ERP-Systems (Vorgabe, wenn kein Firmenname eingetragen ist) – seit 23.11.2026.
- **Git-Identität:** immer `marcbalczynski <189748251+marcbalczynski@users.noreply.github.com>` – nie eine private E-Mail-Adresse in Commits. In zsh die `-c user.name=… -c user.email=…`-Angaben direkt an jeden git-Aufruf schreiben, nicht über eine Variable.
- **Zwei Macs:** vor der Arbeit `git pull` in allen fünf Repos, danach committen und pushen. Commit und Push nur, wenn der Nutzer darum bittet oder es zum vereinbarten Ablauf gehört.
- **Passwörter und Tokens** gibt der Nutzer selbst ein – nie selbst eintippen oder in Dateien schreiben.
- **Sicherheit:** Der ERP-Server läuft nur im eigenen Netz; weitere Härtung nicht als dringend darstellen. Seit 24.11.2026 eingebaut: HTTPS (`PORTAL_TLS=1`, auf dem NAS aktiv), Anmeldung am Server (`PORTAL_AUTH=1`, `erp-system/server/Auth.pm`) und verschlüsselte Sicherungsdateien im ERP-System (`App.backup.encrypt`, openssl-kompatibel) – Anleitungen in `erp-system/server/docker/README.md`.
- Auf dem NAS keine Konfigurationen anderer Stacks/Container lesen.
- **Keine Geschäftsdaten an Anthropic** (Entscheidung 23.11.2026): Daten aus dem ERP-System und seinem Server nicht an Claude/Anthropic übertragen – die MCP-Schnittstelle (`erp-system/server/Mcp.pm`) bleibt abgeschaltet, KI-Funktionen nur lokal. Beim Entwickeln und Testen nur Testdaten verwenden.

**Lokal starten:** `cd ~/repository/erp-system && perl server/server.pl 8080` → http://localhost:8080/ (macOS-Perl reicht, keine Zusatzmodule nötig; Startkonfigurationen `erp`, `erp-https`, `erp-auth`, `erp-inbox`, `erp-smtp`, `erp-shopify` in `~/repository/.claude/launch.json`). Lokal nur mit Testdaten arbeiten; die echten Daten liegen in der MariaDB auf dem NAS.

**NAS (Synology, Portainer):** ERP-System unter `https://10.10.20.229:8443/` (bis 01.12.2026 App-Portal mit dem ERP-System unter `/erp-system/` – leitet um; seit 24.11.2026 HTTPS mit `PORTAL_TLS=1`, `http://…:8080` leitet um; macvlan-Netz `mvl`). Image/Container/Stack heißen weiter `balandurb-portal`, Datenordner `/volume1/docker/balandurb-portal` (Server-Daten in `portal/`, ERP-Daten in `erp-system/`), MariaDB-Datenbank `balandurb`, Benutzer `balandurb_app@localhost` über den Socket `/run/mysqld/mysqld10.sock`. Die MariaDB ist für das ERP-System führend.
- Update: `~/repository/erp-system/server/docker/build-context.sh` → `~/repository/docker-build/balandurb-portal-build.tar`; der Nutzer baut in Portainer das Image `balandurb-portal:latest` neu und erstellt den Container neu („Re-pull image“ aus).
- Prüfen (ohne `PORTAL_AUTH`; mit Anmeldung braucht der Aufruf ein Sitzungs-Cookie): `curl --cacert <portal-ca.crt> -H "X-Portal: 1" https://10.10.20.229:8443/api/db/erp-system/status` (Zertifikat unter `http://10.10.20.229:8080/ca.crt`) – ohne den Header `X-Portal: 1` lehnt der Server API-Aufrufe ab (Name aus der Portal-Zeit).
