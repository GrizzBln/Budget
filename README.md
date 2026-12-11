# 🟠 Budget – mein privates Haushaltsbuch

**Aktuelle Version: 4.0.3** · siehe [Versionsverlauf](#-versionsverlauf)

Web-App fürs iPhone (wie das LadeLog).

**Funktionen (v4)**
- **Leiste:** Übersicht · Fixkosten · ＋ · Ausgaben · Planen
- **Gehaltsmonat:** Zahltag + „zählt für denselben Monat / den Folgemonat“. Ausgaben zählen vom Zahltag bis zum Tag vor dem nächsten Gehalt (z. B. 25.11.–24.12. = Dezember)
- **Übersicht:** „Frei nach Fixkosten“, Geldfluss, „Noch verfügbar“ mit Tagesbudget, Fixkosten und variable Kosten mit Anteilen in %
- **Ausgaben:** Kategorie wird beim Tippen vorgeschlagen (Essen gehen, Freizeit, Gaming, Mode, Laden, Tanken …), Kategorie-Budgets mit Warnung ab 80 %, Neu-Einsortieren bestehender Einträge, Erfolge
- **Auslagen & Schulden:** Ausgabe für andere aufteilen – dein Anteil ist Ausgabe, der Rest Auslage mit Namen; Rückzahlungen (PayPal, Überweisung, bar) werden mit der ältesten Auslage verrechnet und zählen nicht als Einnahme
- **Fixkosten mit Unterposten** (z. B. Wohnung = Miete + Strom + Internet), versioniert („neuer Betrag gilt ab“), **Kredite**, **Sparziele**
- **Planen:** Jahr, Wrapped, Schulden, Sparziele, Fixkosten-Kalender, Abo-Radar mit „Was wäre wenn“, Rücklagen für jährliche Kosten, Wunschliste, CSV-Export
- **Jahres-Wrapped:** dein Jahr als Story (ab Januar auf der Übersicht, danach unter Planen jederzeit)
- **Monatsrückblick**, **Suche**, **Kontoauszüge (PDF)** und **Screenshots** einlesen, **Mehrfachauswahl**, **Importe rückgängig**, **Wiederherstellungspunkte**, **9 Designs**
- PIN + Touch ID / Face ID, AES-256, verschlüsselter Sync zwischen Geräten

## Datenschutz – was wo liegt und wer was sehen kann

| Was | Wo | Geschützt durch | Wer kann es lesen? |
|---|---|---|---|
| App-Code | GitHub Pages (öffentlich) | – | jeder mit Link, enthält aber **keine Daten** |
| Deine Daten | Speicher der App auf dem iPhone/PC | AES-256-GCM, Schlüssel aus deiner PIN (PBKDF2, 310.000 Runden) | nur wer die PIN kennt |
| Sync-Datei | dein **privates** Repo `budget-daten` | AES-256-GCM mit dem Sync-Passwort, vor dem Upload verschlüsselt | GitHub sieht nur Zeichensalat |
| Token, Sync-Passwort | im verschlüsselten Tresor auf dem Gerät | PIN | nur du |
| Backups / Wiederherstellungspunkte | Datei bzw. Gerät | Passwort bzw. PIN | nur du |
| PDFs, Screenshots | werden nur im Arbeitsspeicher ausgewertet | – | werden nirgends hochgeladen |

- **Kein Tracking, keine Werbung, keine Analyse-Dienste.** Die App schickt deine Zahlen an niemanden.
- Externe Abrufe: GitHub (Seite laden, Sync), cdn.jsdelivr.net (nur beim ersten PDF-/Screenshot-Import: Programm-Bibliotheken). Diese Server sehen – wie bei jeder Webseite – deine IP-Adresse, aber keine Inhalte.
- **Grenzen:** Eine 6-stellige PIN schützt gegen neugierige Blicke, ist aber kein Ersatz für die Gerätesperre des iPhones. Wichtigster Schutz bleibt dein iPhone-Code. Fürs Sync-Passwort: lang und einzigartig wählen (z. B. 4–5 zufällige Wörter), denn die Sync-Datei liegt im Netz.
- Wer deinen Token hat (z. B. dein Partner für den Sync), kann die Sync-Datei ohne Sync-Passwort nicht lesen – aber löschen oder überschreiben. Deshalb: eigener Token pro Person, jederzeit einzeln widerrufbar; plus regelmäßig Backups/Wiederherstellungspunkte.

## So bleibt alles privat

| Was | Wo | Wer kann es sehen? |
|---|---|---|
| App-Code (diese Dateien) | GitHub Pages | Theoretisch jeder mit Link – enthält aber **keine einzige Zahl** von dir |
| Deine Daten | Im Browser-Speicher des iPhones, **AES-256 verschlüsselt** mit deiner 6-stelligen PIN | Nur du |
| Sync (optional) | Verschlüsselte Datei in einem **zweiten, privaten** Repo | Nur du – und selbst GitHub sieht nur Zeichensalat |

➡️ Lege **niemals** eine Datei mit deinen Zahlen (z. B. `meine-startdaten-NICHT-hochladen.json`) in dieses Repo.

## Einrichten – komplett im Browser, nichts installieren

1. Auf <https://github.com> einloggen → oben rechts **+** → **New repository**
   - Name: `budget` · Sichtbarkeit: **Public** (nötig für kostenloses GitHub Pages – siehe oben, im Code steht nichts Privates)
   - **Create repository**
2. Auf der leeren Repo-Seite: **uploading an existing file** → alle Dateien aus diesem Ordner hineinziehen (inkl. Ordner `icons` und `sounds`) → **Commit changes**
3. **Settings → Pages** → *Source*: **Deploy from a branch** → Branch **main** / **(root)** → **Save**
4. Nach 1–2 Minuten läuft die App unter `https://DEIN-NAME.github.io/budget/`

## Aufs iPhone holen

1. Adresse in **Safari** öffnen
2. Teilen-Symbol → **Zum Home-Bildschirm**
3. App öffnen → 6-stellige PIN festlegen
4. Gehalt und Fixkosten eintragen (orangenes **+**)

## Optional: Sync zwischen iPhone und MacBook

1. Zweites Repo anlegen: Name `budget-daten`, Sichtbarkeit **Private**, Haken bei *Add a README*
2. Token erstellen: Profilbild → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**
   - Repository access: **Only select repositories** → `budget-daten`
   - Permissions → Repository → **Contents: Read and write**
   - Ablaufdatum z. B. 1 Jahr → Token kopieren
3. In der App: **Einstellungen (Regler-Symbol oben) → Sync über GitHub → Einrichten** → Benutzername, `budget-daten`, Token und ein **Sync-Passwort** eintragen
4. Auf dem zweiten Gerät dasselbe eintragen (gleiches Sync-Passwort) – der Stand wird geladen

Danach lädt die App nach jeder Änderung automatisch hoch und holt beim Entsperren den neuesten Stand.

## Kontoauszüge (PDF) importieren

*Plus-Menü → Kontoauszüge (PDF)*, oder unter *Jahr*, *Eingänge* bzw. *Einstellungen*. Mehrere PDFs auf einmal auswählen (z. B. alle Auszüge eines Jahres aus der Dateien-App).

- Ausgewertet wird **nur auf dem Gerät**. Beim ersten Mal lädt die App den PDF-Leser (pdf.js, ca. 2 MB) von cdn.jsdelivr.net – deine PDFs werden nicht übertragen.
- Passwortgeschützte PDFs: Die App fragt nach dem Passwort.
- Automatische Zuordnung, vor dem Übernehmen prüfbar:
  - **Gehalt** → ersetzt/ergänzt das Gehalt des Monats (schon vorhandene gleiche Beträge werden erkannt)
  - **Zinsen** → werden ignoriert (zeigt die Banking-App bereits an)
  - **Abbuchungen, die zu Fixkosten oder Kreditraten passen** → nur bestätigt, nicht doppelt gezählt
  - **Wiederkehrende Abbuchungen** (≥ 3 Monate) → Vorschlag „als neue Fixkosten anlegen“
  - **Umbuchungen** zu Unterkonten/Tagesgeld, Überweisungen an/von dir selbst und ans Gemeinschaftskonto → ignoriert (umstellbar)
  - **Mehrere Konten im PDF** (z. B. Revolut: Girokonto + „Einzahlung“-Unterkonten) → du wählst, welche berücksichtigt werden (Standard: nur Girokonto)
  - **Auswahl:** alles einzeln an-/abhakbar, „alle an/aus“ je Abschnitt; Alltagsausgaben und unklare Eingänge (PayPal, Erstattungen, Personen) sind standardmäßig nicht angehakt
  - Rest → Alltagsausgaben (optional) oder sonstige Eingänge
- Funktioniert mit Text-PDFs (Vorzeichen, S/H oder Soll-/Haben-Spalten). Eingescannte Auszüge (Bilder) werden nicht erkannt.

## Weitere Personen

Die App kann jeder mit dem Link nutzen – **jede Person hat ihren eigenen, getrennten Tresor** auf ihrem iPhone mit eigener PIN. Niemand sieht die Zahlen der anderen.

1. In der App: *Einstellungen → Für eine andere Person einrichten → Link teilen*
2. Die Person öffnet den Link in **Safari** → Teilen → **Zum Home-Bildschirm**
3. App öffnen, eigene PIN festlegen – fertig

### Partner über dein GitHub (ohne eigenes Konto)

Erstelle für deinen Partner einen **zweiten Token** (gleiches Vorgehen wie bei dir, nur Repo `budget-daten`, *Contents: Read and write*, Name z. B. `Budget-Partner`). So kannst du seinen Zugang jederzeit einzeln widerrufen.

In seiner App unter *Einstellungen → Sync über GitHub*:

| Feld | Gemeinsames Haushaltsbudget | Getrenntes eigenes Budget |
|---|---|---|
| Benutzername | dein GitHub-Name | dein GitHub-Name |
| Repo | `budget-daten` | `budget-daten` |
| Token | sein Token | sein Token |
| Dateiname | `budget.enc.json` (wie bei dir) | eigener, z. B. `budget-partner.enc.json` |
| Sync-Passwort | **dasselbe** wie deins | **eigenes** |

Beim getrennten Budget kann er deine Datei ohne dein Sync-Passwort nicht lesen.

## Updates

Neue Dateien über **Add file → Upload files** hochladen (gleichnamige werden ersetzt). In der App dann einfach **von oben nach unten ziehen** – sie erkennt die neue Version und lädt sie. Die Versionsnummer steht unter *Einstellungen → Version*.

## Wichtig

- **PIN vergessen = Daten weg.** Deshalb ab und zu unter *Einstellungen* ein verschlüsseltes Backup in iCloud Drive speichern (oder Sync nutzen).
- Die App sperrt sich nach 1 Minute im Hintergrund.
- **Screenshot-Import:** Beim ersten Mal lädt die App das Texterkennungs-Programm (Tesseract, ca. 10 MB) von cdn.jsdelivr.net. Dabei wird **nichts** von dir übertragen – die Bilder werden ausschließlich auf dem iPhone ausgewertet. Erkennung immer kurz prüfen, bevor du übernimmst.

## 📜 Versionsverlauf

Schema: **Haupt.Neben.Fehlerbehebung** – z. B. 2.1.0 = neue Funktionen, 2.1.1 = nur Fehler behoben, 3.0.0 = großer Umbau.

### 4.0.3 – 11.12.2026
- 🏦 Kredite: Frage „Rate für diesen Monat schon abgebucht?“ – die Restraten stimmen jetzt auch, wenn ein Kredit mitten im Monat angelegt wird
- 🏦 Mit Abbuchungstag zählt die Rate ab diesem Tag als bezahlt
- 🏦 Cent-Reste aus Rundung erzeugen keinen Extra-Monat mehr

### 4.0.2 – 02.12.2026
- 🏷️ Neu einsortieren: einzelne Einträge auswählen und pro Eintrag eine andere Kategorie wählen
- 🧠 Gelernte Händler: Kategorie ändern (optional auch für bestehende Einträge), einzeln vergessen, Suche

### 4.0.1 – 02.12.2026
- 🎁 Jahres-Wrapped erst ab Januar (vorher unter Planen nur angekündigt)

### 4.0.0 – 02.12.2026
- 🧭 Neue Leiste: Übersicht · Fixkosten · ＋ · Ausgaben · Planen (Jahr, Schulden, Sparziele & Co. unter „Planen“)
- 📅 Gehaltsmonat: Ausgaben zählen vom Zahltag bis zum Tag vor dem nächsten Gehalt; „Noch verfügbar“ mit Tagesbudget
- 🥧 Variable Kosten auf der Übersicht mit Anteilen in %; Kategorie-Budgets mit Warnung ab 80 %
- 🏷️ Detailliertere Kategorien (Essen gehen, Freizeit, Gaming, Mode, Technik, E-Auto laden, Tanken, Geschenke, Reisen) mit Vorschlag beim Tippen; bestehende Einträge neu einsortieren
- 🤝 Auslagen & Schulden mit Personen, Rückzahlungen (zählen nicht als Einnahme)
- 🧩 Fixkosten mit Unterposten
- 🗓️ Planen: Fixkosten-Kalender, Abo-Radar mit „Was wäre wenn“, Rücklagen, Wunschliste, Erfolge, CSV-Export
- 🎁 Jahres-Wrapped
- 📈 Zinsen werden nicht mehr erfasst; vorhandene Zinseinträge einmalig entfernt (Wiederherstellungspunkt wird vorher angelegt)
- 📆 Jahr 2025 erscheint nicht mehr, wenn dort nur das Gehalt für Januar 2026 liegt
- 🐞 Menüleiste bleibt beim Scrollen und nach der Tastatur fest; Hänger beim Ziehen zum Aktualisieren (abgebrochene Gesten, langsames Netz) und durch die animierte Hintergrund-Unschärfe behoben

### 3.6.0 – 01.12.2026
- 💶 **Gehaltseingang** (*Einstellungen*): Zahltag und ob das Gehalt für denselben oder den **Folgemonat** zählt. Gespeichert wird weiterhin im Monat des Eingangs (passt zum Kontoauszug-Import) – Übersicht, Jahr, Rückblick und Suche rechnen es dem richtigen Monat zu
- 🔔 „Gehalt fehlt“ erscheint erst 3 Tage nach dem Zahltag (statt am Monatsersten)
- 🔎 Suche findet Beträge auch mit Tausenderpunkt (z. B. „2.689,50“)

### 3.5.0 – 29.11.2026
- ☑️ **Mehrfachauswahl** in Suche, Alltag, Eingängen und Fixkosten: „Auswählen“ → markieren oder „Alle“ → Löschen, mit Rückgängig
- 🕘 **Importe verwalten** (*Einstellungen*): jeder Kontoauszug-/Screenshot-Import ist ein Paket, komplett rückgängig machbar – ersetzte Gehälter bekommen ihren alten Wert zurück
- 🧹 **Frühere Importe aufräumen** (vor 3.5): nach Art auswählen (Alltag, sonstige Eingänge, Zinsen, angelegte Fixkosten, Gehälter) und auf einmal entfernen
- ♻️ **Wiederherstellungspunkte**: automatisch vor jedem Import, Löschen, Backup-Import und Wiederherstellen (letzte 8, verschlüsselt); manuell „Jetzigen Stand merken“
- 📝 README: Abschnitt Datenschutz

### 3.4.0 – 28.11.2026
- 🔎 **Suche** (Lupe oben rechts): Fixkosten, Kredite, Eingänge, Alltag, Sparziele – nach Händler, Kategorie, Monat („Oktober“) oder Betrag („12,99“); Filter je Bereich, Summe der Treffer, Tippen öffnet den Eintrag
- 🔒 **Geschützte Prüflisten** (PDF & Screenshot): Tippen daneben oder Wischen schließt nicht mehr – nur „Abbrechen“ mit Rückfrage
- 📄 Offene Kontoauszug-Prüfung kann fortgesetzt werden (z. B. nach Auto-Sperre, Hinweis auf der Übersicht); „Weitere PDFs hinzufügen“ behält bisherige Haken
- 🐞 „alle an“ hakt bereits erfasste Buchungen nicht mehr an

### 3.3.0 – 28.11.2026
- 🎨 9 Designs unter *Einstellungen → Design*: **Glut** (Orange), **Sonnenblume** (Gelb), **Zitronensorbet** (Gelb, hell), **Abendrot** (Koralle/Pink), **Tiefsee** (Türkis/Blau), **Matcha** (Grün, hell), **Mitternacht** (Lila Neon), **Kirschblüte** (Rosa, hell), **Graphit** (schwarz-weiß)
- 👤 Pro Gerät bzw. Person – wird nicht synchronisiert; auch der Sperrbildschirm erscheint im gewählten Design
- Alle Farben laufen jetzt über Design-Variablen (Akzent, Karten, Schrift, Verlauf, Leuchten, Tab-Leiste)

### 3.2.0 – 28.11.2026
- 🏦 Import an Revolut-Auszüge angepasst (Spalten Geldausgang/Geldeingang, Abschnitte Girokonto/Einzahlung, Kontoinhaber-Erkennung)
- 🗂️ Kontenauswahl in der Prüfliste – Standard: nur das Girokonto
- 📈 Zinsen je Monat zusammengefasst (aus allen Unterkonten) und **nicht mehr als Einnahme** gezählt – angezeigt als „Zinsen erhalten · nicht eingerechnet“
- 🔁 Umbuchungen zu Unterkonten, Eigenüberweisungen und Gemeinschaftskonto werden erkannt
- ☑️ „alle an/aus“ je Abschnitt; Alltag und unklare Eingänge standardmäßig abgewählt; strengerer Fixkosten-Abgleich (keine Zufallstreffer bei gleichem Betrag); bessere Namen und Kategorien

### 3.1.0 – 28.11.2026
- 📄 Kontoauszüge als PDF einlesen – mehrere auf einmal für ein ganzes Jahr, passwortgeschützte PDFs möglich, Auswertung nur auf dem Gerät
- 🔎 Automatische Zuordnung mit Prüfliste: Gehalt (ersetzt/ergänzt), Zinsen, sonstige Eingänge, Abgleich mit Fixkosten & Kreditraten, wiederkehrende Abbuchungen als neue Fixkosten, Umbuchungen ignorieren, Rest als Alltag; Doppelte werden erkannt
- 📈 Neue Eingangsart **Zinsen** (Tagesgeld, netto nach Kapitalertragsteuer/Soli) in Übersicht, Eingänge, Jahr und Rückblick

### 3.0.0 – 27.11.2026
- 🧭 Neue Ausrichtung als **Fixkosten-Analyse**: Hauptzahl „Frei nach Fixkosten“, Geldfluss-Karte, Fixquote
- 📊 Neuer Tab **Jahr** (ersetzt „Monat“): Gehalt gesamt, Ø, höchster/niedrigster Monat, Diagramm, Jahresbilanz, Monatstabelle
- 📅 **Monatsrückblick** mit Vergleich zum Vormonat, Fixquote, Sparquote, automatischen Erkenntnissen (Gehaltsänderung, neue/geänderte/weggefallene Fixkosten, Kreditstand, Sparziele) und Ausblick
- 🎁 **Sonstige Eingänge** getrennt vom Gehalt; bestehende Einträge werden automatisch zugeordnet (Name mit „Gehalt/Lohn“ = Gehalt)
- 🧾 Alltagsausgaben als optionaler Bereich mit **Prognose Monatsende**; erreichbar über die Übersicht
- ➕ Erfassen-Menü: Gehalt und Fixkosten zuerst, Sonstiges & Alltag darunter

### 2.6.2 – 27.11.2026
- 🐞 Gehalt stapelte sich über die Monate (geschätzter Vormonatswert wurde beim Hinzufügen als echter Eintrag mitkopiert) – behoben; betroffene Monate werden beim ersten Öffnen automatisch bereinigt
- 🐞 Fixkosten: Startmonat wird beim Bearbeiten korrekt angezeigt (nicht mehr der gerade gewählte Monat); neues Feld „Endet nach“; „Neuer Betrag gilt ab“ erscheint nur bei Betragsänderung

### 2.6.1 – 27.11.2026
- 🐞 Kredite mit Start in der Zukunft: Startmonat („Erste Rate im“) wird nicht mehr auf den aktuellen Monat zurückgesetzt; Raten zählen erst ab der ersten Rate; Laufzeit und Enddatum werden ab Start berechnet; Feld heißt dann „Kreditbetrag zum Start“

### 2.6.0 – 27.11.2026
- 🔓 Entsperren mit Touch ID / Face ID über einen Passkey (WebAuthn-PRF): *Einstellungen → Touch ID / Face ID* einschalten. Die PIN wird mit einem Schlüssel verschlüsselt, den nur der Fingerabdruck freigibt; PIN bleibt als Ausweg. Fingerabdruck-Taste unten links im Tastenfeld. Benötigt iOS 18 oder neuer.

### 2.5.0 – 27.11.2026
- 💸 Viel mehr Geld: ca. 45 Scheine – Schwall vom Speichern-Knopf plus Geldregen von oben über den ganzen Bildschirm
- 💶 Realistischere Scheine im Stil der Euro-Serie (5 € bis 200 €): echte Farben, Torbogen-Motiv je Schein, Sternenkranz, Silberstreifen, „EURO ΕΥΡΩ“ – bewusst stilisiert (keine Banknoten-Kopie)
- ➕ Plus-Knopf in der unteren Leiste exakt zentriert, rund und weiß

### 2.4.0 – 27.11.2026
- 💰 Neuer Standard-Sound „Katsching!“ als Datei `sounds/katsching.mp3` (Stille entfernt, auf 1,6 s gekürzt, lauter) – andere Sounds weiter wählbar
- ⚠️ Beim Update den Ordner `sounds` mit hochladen

### 2.3.0 – 27.11.2026
- 🎵 Eigener Sound: kurze Audiodatei (MP3, M4A, WAV) aus der Dateien-App als Speicher-Sound wählen – bleibt nur auf dem Gerät (nicht auf GitHub), Stille am Anfang wird abgeschnitten, max. 4 Sekunden

### 2.2.0 – 27.11.2026
- 🤑 Neuer Standard-Sound „Ka-Sching!“ (Verkaufs-Sound im eBay-Stil, selbst erzeugt) – wählbar: Ka-Sching, Registrierkasse, Münzen oder aus (*Einstellungen → Sound*, antippen zum Anhören)
- 📲 *Für eine andere Person einrichten*: Link teilen + Kurzanleitung in der App
- ☁️ Sync: frei wählbarer Dateiname – getrennte oder gemeinsame Budgets im selben Repo

### 2.1.0 – 27.11.2026
- 💶 Kassen-Sound („Ka-Ching“) beim Speichern – in den Einstellungen abschaltbar (bei aktivem Stummschalter am iPhone ggf. lautlos)
- 💸 Geldscheine (5 € bis 100 €) fliegen durch die Luft statt Konfetti
- 📱 Sperrbildschirm passt sich der Displayhöhe an – Logo auf dem iPhone-Duo-Außendisplay nicht mehr gestaucht/abgeschnitten
- 🔄 Ziehen zum Aktualisieren: holt den Sync-Stand und erkennt neue App-Versionen
- ☁️ Sync führt Änderungen von PC und iPhone zusammen statt zu überschreiben (je Eintrag gewinnt die neuere Änderung, Gelöschtes bleibt gelöscht); automatischer Abgleich beim Zurückkehren in die App und alle 3 Minuten
- 🏷️ Versionsnummer und „Was ist neu“ in den Einstellungen, Hinweis nach einem Update

### 2.0.0 – 27.11.2026
- 📅 Monate mit Historie – Gehalt jeden Monat neu eintragen, Verlauf über 6 Monate
- 🗂️ Fixkosten versioniert („gilt ab Monat“), Historie bleibt korrekt
- 🐷 Sparen zählt als Ausgabe (keine Doppelbelastung)
- 📷 Variable Ausgaben per Screenshot aus der Banking-App (Texterkennung auf dem Gerät) mit lernenden Kategorien
- 🏦 Kredite & Abzahlungen mit Restschuld, Zins und Enddatum
- 🎯 Frei definierbare Sparziele mit Fortschritt und Einzahlungen
- ➕ Neues Schnellmenü über das orange Plus

### 1.0.0 – 27.11.2026
- 🚀 Erste Version: Gehalt, Fixkosten, Kategorien, Übersicht mit Ring und Balken, Fälligkeiten
- 🔐 6-stellige PIN, AES-256-Verschlüsselung auf dem Gerät, Auto-Sperre
- ☁️ Optionaler verschlüsselter Sync über privates GitHub-Repo, verschlüsseltes Backup
