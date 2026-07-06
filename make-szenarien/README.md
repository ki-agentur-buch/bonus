# Make-Szenarien: Modul für Modul

Hier findest du für jeden Mitarbeiter die Kette der Make-Module als Text – in genau der Reihenfolge, in der du sie in Make anlegst. Diese Listen sind aus den Kapiteln 4 bis 8 extrahiert.

> **Warum hier keine fertige `.json`-Importdatei liegt (ehrlich erklärt):** Eine importierbare Make-Blueprint-Datei hängt an internen Modul-Kennungen und App-Versionen, die Make laufend ändert. Eine „von außen" gebaute Datei würde bei dir womöglich gar nicht sauber importieren – und ein kaputter Import kostet mehr Zeit, als das Szenario einmal selbst zu bauen. Deshalb bekommst du hier die **verlässliche Modul-für-Modul-Anleitung** statt einer Datei, die vielleicht bricht. Alles, was du brauchst, steht hier als Text; der Aufbau dauert je Szenario nur wenige Minuten. Wenn du magst, exportierst du dir dein fertiges Szenario danach selbst als Blueprint (Szenario-Menü → *Export Blueprint*) und hast deine eigene, garantiert passende `.json`.

**Modulnamen (Stand 2026):** Make hat die OpenAI-Module 2025 umbenannt. Aktuell heißen sie **„Generate a completion"** (früher „Create a Completion") und **„Generate a transcription"** (früher „Create a Transcription"). Notion nennt Datenbank-Einträge heute **„Create a Data Source Item"** (früher „Create a Database Item"). Siehst du in deiner Oberfläche noch die alten Namen, tun sie dasselbe.

**Testen (gilt für alle Szenarien):** Bau nicht alles auf einmal. Nutze in Make **„Run once"**, um einzelne Zweige zu prüfen, bevor du das Szenario scharf schaltest. So weißt du bei einem Fehler immer genau, welches Modul hakt.

---

## Mitarbeiter 1 — Content-Manager (Kapitel 4)

1. **Google Drive: Watch Files in a Folder** — der Auslöser. Überwacht deinen Sprachnotiz-Ordner. „Folder" = dein Ordner (z. B. `/Content-Sprachnotizen`), „Watch" = „By created time". Gibt die Datei-ID weiter.
2. **Tools: Set variable** — legt deine Brand-Voice als Variable an. „Variable name" = `brand_voice`, „Variable value" = der Inhalt deiner Brand-Voice-Datei. (Die folgenden Modulnummern verschieben sich dadurch um eins – entscheidend ist die Reihenfolge.)
3. **Google Drive: Download a File** — holt die Audiodatei. „File ID" aus Modul 1. Ausgabe: Binärdaten.
4. **OpenAI: Generate a Transcription** — die Verschriftlichung. „File" = Datei aus Modul 3 (`Data`), „Language" = „German". Ausgabe: der Rohtext = ab jetzt `{{transkript}}`. (Alternativ ein spezialisierter Dienst wie ElevenLabs Scribe.)
5. **OpenAI: Generate a Completion (Blogartikel)** — erster Denker-Aufruf. „Messages" = Prompt 1. `{{transkript}}` = Mapping auf Modul 4 (`Text`), `{{brand_voice}}` = Variable aus Modul 2. (In der Kategorie „Chat and Assistant"; nicht mit „Generate a response" verwechseln.)
6. **OpenAI: Generate a Completion (LinkedIn-Posts)** — zweiter Denker-Aufruf. „Messages" = Prompt 2. „Response format" auf **JSON**. Mappings wie Modul 5.
7. **Tools: Parse JSON** — zerlegt die JSON-Antwort aus Modul 6 in die drei Einzel-Posts. „JSON string" = Ausgabe Modul 6. Ergebnis: Array `posts[]` mit `aufhaenger` und `text`.
8. **OpenAI: Generate a Completion (Newsletter)** — dritter Denker-Aufruf. „Messages" = Prompt 3. Mappings wie Modul 5. Ausgabe: Betreff + Newsletter-Text.
9. **Notion: Create a Data Source Item** — die Ablage. „Titel" = Thema/Datum, „Blogartikel" = Modul 5, „LinkedIn-Posts" = die drei geparsten Posts aus Modul 7 (nicht die rohe JSON aus Modul 6), „Newsletter" = Modul 8, „Status" = „Zur Freigabe", „Datum" = `now`.
10. **Benachrichtigung** (Email: Send an Email oder Slack: Create a Message) — Text: „Dein Content-Paket zum Thema [Titel] liegt in Notion bereit."

**Jeden Post einzeln ablegen (optional):** Zwischen Modul 7 und 9 ein **Iterator** („Array" = `posts[]`) plus ein eigenes **Notion: Create a Data Source Item** pro Durchlauf.

**Testen:** Zuerst nur Module 1–5 und 9 (Blogartikel-Zweig), dann Posts (6–7) und Newsletter (8) ergänzen.

---

## Mitarbeiter 2 — Vertriebs-Assistent (Kapitel 5)

1. **Email/IMAP: Watch emails** (bzw. **Gmail: Watch emails**) — der Auslöser. Überwacht dein Postfach („Posteingang", „Ungelesene Mails"). Liefert Betreff, Absendername, Absender-Adresse, Textkörper.
2. **OpenAI (ChatGPT): Generate a Completion** — Kategorisierung, Prompt 1. **Response format = JSON**, `{{mail_text}}` = **Text content** aus Modul 1. Verbindung in der **EU-Datenzone**.
3. **Tools: Parse JSON** — übersetzt die JSON-Antwort in `kategorie`, `dringlichkeit`, `lead_score`, `begruendung`.
4. **Router** — verzweigt nach `kategorie`. Weg A für „anfrage" und „bestandskunde" (bekommen Entwurf), Weg B für „spam"/„sonstiges" (nur ablegen/verwerfen). Filter Weg A: nur wenn `kategorie` = „anfrage" ODER „bestandskunde".
5. **OpenAI (ChatGPT): Generate a Completion** (auf Weg A) — Antwortentwurf, Prompt 2. `{{mail_text}}` = Text content aus Modul 1, `{{brand_voice}}` = deine hinterlegte Brand-Voice. Ergebnis beginnt mit `[NAME]`.
6. **Tools: Set variable** — der Namens-Ersatz. Variable `antwort_final` = `replace(<Antworttext aus Modul 5>; "[NAME]"; <Absendername aus Modul 1>)`.
7. **Notion: Create a Data Source Item** — Titel = Betreff; „Kategorie" = `kategorie`; „Dringlichkeit" = `dringlichkeit`; „Lead-Score" = `lead_score`; „Begründung" = `begruendung`; „Antwortentwurf" = `antwort_final`; „Absender" = Absender-Adresse. Ansicht absteigend nach „Lead-Score" sortieren.

Alternativ in Modul 7 direkt einen **E-Mail-Entwurf (Draft)** im Postfach anlegen.

**Testen:** Selbst eine Test-Mail schicken. Achte auf: Kommt aus Modul 2 sauberes JSON? Zeigt Modul 3 die vier Felder? Steht in Modul 6 der echte Name statt `[NAME]`?

---

## Mitarbeiter 3 — Recherche-Analyst (Kapitel 6)

1. **RSS: Retrieve RSS feed items** — holt neue Beiträge einer Quelle. „URL" = Feed-Adresse (z. B. `https://www.fachportal-beispiel.de/feed`), „Maximum number of returned items" = z. B. 20. Für jede weitere RSS-Quelle ein eigenes solches Modul. (Alternativ Trigger **RSS: Watch RSS feed items**.)
2. **Tools: Array aggregator** — sammelt die Beiträge aus allen RSS-Modulen zu EINEM Bündel. Aggregierte Felder pro Beitrag: `title`, `summary` (bzw. `description`), `link`. Ergebnis wandert in `{{artikel_sammlung}}`.
3. **OpenAI (ChatGPT): Generate a Completion** — der Denker-Aufruf. „Model" = aktuelles Textmodell. „Messages/Prompt" = der komplette Verdichtungs-Prompt. `{{artikel_sammlung}}` = Ergebnis des Array aggregators, `{{meine_branche}}` = dein fester Branchentext. „Temperature" niedrig (z. B. 0.3).
4. **Notion: Create a Page** (oder **Create a Data Source Item**) — „Title" = `Markt-Briefing KW {{kalenderwoche}}`, „Content/Page body" = Ausgabe des OpenAI-Moduls (`choices[].message.content`). Bei Datenbank zusätzlich ein Datums-Feld.
5. **Email: Send an email** (optional) — schickt das Briefing zusätzlich per Mail. „To" = deine Adresse, „Subject" = `Dein Markt-Briefing – KW {{kalenderwoche}}`, „Content" = Text aus dem OpenAI-Modul.

**Zeitplan:** In den *Scheduling*-Einstellungen des Szenarios *Run scenario → At regular intervals* bzw. *Days of the week* auf **jeden Montag, 06:00 Uhr**.

**Quellen ohne RSS:** Überwachungsdienst, der aus einer Webseite einen RSS-Feed erzeugt, oder Newsletter-Abo in einem eigenen Postfach per **Email: Watch emails**.

**Testen:** Vor dem Zeitplan einmal **„Run once"** – hier besonders wichtig, weil das Szenario sonst nur montags läuft.

---

## Mitarbeiter 4 — Buchhaltungs-Vorbereiter (Kapitel 7)

Der Workflow hat eine **Weiche** (Router): Zweig A für Bild/PDF (Vision-KI), Zweig B für echte E-Rechnungen. Beide münden in dieselbe Belegtabelle.

1. **Google Drive: Watch Files in a Folder** — der Wächter. Überwacht den Ordner `Belege_Eingang`, startet bei neuer Datei (Foto, PDF oder XML).
2. **Router** — die Weiche. Zweig A (Filter „Bild/PDF"): nur wenn Dateiname auf `.jpg`, `.jpeg`, `.png` oder `.pdf` endet. Zweig B (Filter „E-Rechnung"): nur wenn Name auf `.xml` endet (oder ZUGFeRD-PDF mit eingebettetem XML).

**Zweig A — Foto-/PDF-Weg (Vision-KI):**

3. **Google Drive: Download a File** — holt die Bilddatei. Datei-ID aus Modul 1.
4. **OpenAI: Analyze Images (Vision)** — der Denker mit Bildverständnis. Textfeld = der Auslese-Prompt. Bild-Feld = Datei aus Modul 3 (das echte `{{beleg_bild}}`). Sauberes JSON erzwingt hier der Prompt selbst.
5. **Parse JSON** — zerlegt in `lieferant`, `datum`, `brutto_betrag`, `netto_betrag`, `steuersatz`, `steuerbetrag`, `kategorie`, `waehrung`, `konfidenz`.
6. **Notion: Create a Data Source Item** — schreibt eine neue Zeile: Lieferant ← `lieferant`, Datum ← `datum`, Brutto ← `brutto_betrag`, Netto ← `netto_betrag`, Steuersatz ← `steuersatz`, Steuerbetrag ← `steuerbetrag`, Kategorie ← `kategorie`, Währung ← `waehrung`, Konfidenz ← `konfidenz`, Belegbild ← Link zur Datei aus Modul 1.

**Zweig B — E-Rechnungs-Weg (Datensatz direkt):**

7. **Google Drive: Download a File** — lädt die XML-Datei (bzw. ZUGFeRD-PDF).
8. **XML parsen** — liest die strukturierten Daten aus dem XRechnung-/ZUGFeRD-Datensatz. Kein Denker nötig; Konfidenz fix auf „hoch".
9. **Notion: Create a Data Source Item** — schreibt in **dieselbe** Belegtabelle wie Modul 6, mit denselben Feldern.

**Zweifelsfall-Markierung (in Zweig A):** Zwischen Modul 5 und der Ablage eine kleine Verzweigung: Wenn `konfidenz` = `niedrig`, zusätzlich ein Kennzeichen setzen (z. B. „Prüfen: ja" oder Tag ⚠️).

**Testen:** Einen Beispielbeleg in den Ordner werfen und **„Run once"**; zusätzlich einen bewusst verschmierten Test-Bon, um die Konfidenz-Markierung zu prüfen.

---

## Mitarbeiter 5 — Office-Manager (Kapitel 8)

1. **Trigger — der Eingang für Gedanken.** Einer von drei Auslösern:
   - **Google Drive: Watch Files in a Folder** – überwacht einen Ordner (z. B. „Sprachnotizen").
   - **Email (IMAP): Watch emails** bzw. **Gmail: Watch emails** – überwacht ein Postfach/Label (z. B. weitergeleitete Mails).
   - **Custom Webhook** – für die Schnelleingabe getippter Notizen (an ein Handy-Kürzel oder Formular gehängt).
2. **OpenAI: Generate a Transcription** (optional) — nur bei Sprachnotizen. „File" = Datei aus Modul 1 (bei Google Drive vorgeschaltet **Download a File**). Ausgabe: das Transkript. Bei getippten Notizen überspringen.
3. **Tools: Set variable („heute")** — Variable `heute` = `{{formatDate(now; "YYYY-MM-DD")}}`. Füttert den Platzhalter `{{heute}}`.
4. **OpenAI (ChatGPT): Generate a Completion** — der Denker, Prompt 1 (Zerlege-Anweisung). `{{notiz_text}}` = Text aus Modul 2 bzw. Mail-/Webhook-Text; `{{heute}}` = Variable aus Modul 3. **Response format = JSON**.
5. **Parse JSON** — verwandelt die Antwort in die Arrays `aufgaben`, `termine`, `kontakte`, `merk_infos`.
6. **Router** — verzweigt in vier Wege, einen je Kategorie. Jeder Weg bekommt einen eigenen Iterator und ein Zielmodul.
7. Die vier Zielwege:
   - **7a — Iterator + Notion: Create a Data Source Item (Aufgaben).** Iterator über `aufgaben`. Mapping: *Name* = `titel`, *Fälligkeit* (Date) = `faelligkeit`.
   - **7b — Iterator + Google Calendar: Create an Event (Termine).** Iterator über `termine`. Mapping: *Summary* = `titel`, *Start Date* = `datum` (+ `uhrzeit`, sonst ganztägig).
   - **7c — Iterator + Notion: Create a Data Source Item (Kontakte).** Iterator über `kontakte`. Mapping: *Name* = `name`, *Telefon* = `telefon`, *E-Mail* = `email`.
   - **7d — Iterator + Notion: Create a Page (Merk-Infos).** Iterator über `merk_infos`, pro Info eine Notiz-Seite.
8. **Rückmeldung** — z. B. **Email: Send an email** an dich selbst: „Angelegt: 1 Kontakt, 1 Aufgabe, 1 Termin."

**Meeting-Variante (schlank):** Trigger (Audio/Text) → optional Transkription (Modul 2) → **OpenAI: Generate a Completion** mit **Prompt 2** (ohne JSON, weil lesbarer Text gewünscht) → **Notion: Create a Page** für die Zusammenfassung. Die erkannten To-dos zusätzlich durchs Zerlege-Szenario schicken.

**Testen:** Beispielnotiz in den überwachten Ordner legen (oder Testmail schicken) und **„Run once"**; besonders prüfen, ob der Router die vier Kategorien richtig verteilt.

---

*Ausführliche Erklärung: siehe die Kapitel 4 bis 8 im Buch.*
