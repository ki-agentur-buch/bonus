# Branchen-Blueprints: Vier Komplett-Setups zum Nachbauen

Aus Kapitel 11. Vier konkrete Baupläne für typische Solo-Berufe. Jeder zeigt, welche Mitarbeiter für diese Branche am meisten bringen, wie sie zusammenspielen und was am Ende dabei herauskommt. Such dir den heraus, der deinem Geschäft am nächsten kommt – oder misch dir aus mehreren dein eigenes Setup zusammen.

> Die meisten erfolgreichen 1-Personen-KI-Agenturen laufen mit zwei oder drei gut gewählten Mitarbeitern – nicht mit fünf. Du brauchst die zwei oder drei, die deinen größten Engpass lösen, in der richtigen Reihenfolge aufgebaut.

---

## Blueprint 1 — Der Coach / Berater

**Ausgangslage.** Der Coach lebt von Sichtbarkeit und Vertrauen. Sein Engpass: Die Content-Produktion frisst Zeit, und zwischen den Coaching-Sessions gehen Anfragen und Terminkoordination unter. Verkaufen kann nur er selbst – aber alles drumherum raubt ihm die Energie dafür.

**Welche Mitarbeiter (in dieser Reihenfolge):**
1. **Mitarbeiter 1 (Content-Manager)** – das Fundament. Aus einer Sprachnotiz entsteht das Content-Paket, das den Coach sichtbar hält.
2. **Mitarbeiter 2 (Vertriebs-Assistent)** – fängt die Anfragen auf, die der Content erzeugt.
3. **Mitarbeiter 5 (Office-Manager)** – hält Termine, Wiedervorlagen und Session-Notizen zusammen.

**So spielen sie zusammen.** Der Content-Manager veröffentlicht einen Post, der eine Interessentin anzieht. Sie schreibt – der Vertriebs-Assistent erkennt die Anfrage, bewertet sie und legt einen Antwortentwurf mit Terminvorschlag bereit. Sagt sie zu, trägt der Office-Manager den Termin ein und setzt eine Wiedervorlage „zwei Tage vorher Unterlagen schicken". Aus einem einzigen Post wird so eine lückenlose Kette bis zur gebuchten Session.

**Der konkrete Bauplan (Verkettung).** Die Übergabe vom Vertriebs- zum Office-Manager ist der entscheidende Griff. Zwei saubere Wege:
- **Weg A – anhängen.** Ans Ende des Vertriebs-Szenarios kommt ein **Router**. Erkennt der Denker im Antwortentwurf den Status „Termin bestätigt", führt der eine Router-Zweig zu zwei zusätzlichen Modulen: **Notion: Create a Data Source Item** (die Wiedervorlage mit Fälligkeitsdatum) und **Google Calendar: Create an Event** für den Session-Termin. Der andere Zweig (Interessent zögert) legt nur eine Nachfass-Notiz an.
- **Weg B – entkoppeln.** Der Vertriebs-Assistent schreibt jeden neuen Lead als Zeile in eine Notion-Datenbank. Ein **zweites Szenario** hat **Notion: Watch Data Source Items** als Trigger und reagiert auf genau diese neuen Einträge. Vorteil: Die beiden Mitarbeiter laufen unabhängig. Für den Anfang ist Weg A einfacher, Weg B ist die sauberere Endstufe.

**Beispiel-Stack.** Denker: ChatGPT (aktuelles Modell). Brücke: Make (EU-Datenzone). Gedächtnis: Notion. Kalender/Buchung: Calendly oder Cal.com. Transkription: ElevenLabs Scribe oder Whisper im OpenAI-Modul.

**Startpunkt & Aufwand.** Content-Manager (Kap. 4) zuerst, ein halber bis ganzer Tag. Dann Vertriebs-Assistent (Kap. 5), ein weiterer halber Tag. Zuletzt Office-Manager (Kap. 8), ein paar Stunden. In Summe: ein Wochenende für alle drei.

---

## Blueprint 2 — Der Freelancer / Kreative

**Ausgangslage.** Der Freelancer (Texterin, Designer, Fotografin, Entwickler) verkauft Projektarbeit. Jede Stunde Verwaltung ist eine nicht verkaufte Stunde. Sein Engpass: Akquise-Content fällt hinten runter, Angebote zu schreiben dauert, und die Belege fürs Finanzamt sammeln sich in der Schuhschachtel.

**Welche Mitarbeiter:**
1. **Mitarbeiter 1 (Content-Manager)** – für regelmäßige Akquise-Sichtbarkeit.
2. **Mitarbeiter 4 (Buchhaltungs-Vorbereiter)** – nimmt die ungeliebte Belegarbeit ab.
3. **Mitarbeiter 5 (Office-Manager)** – zerlegt Projektnotizen, Angebots-Ideen und Termine in saubere Aufgaben.

**So spielen sie zusammen.** Während der Freelancer an einem bezahlten Projekt arbeitet, läuft im Hintergrund alles weiter: Der Content-Manager hält die Akquise am Leben, jeder unterwegs fotografierte Beleg wird vom Buchhaltungs-Vorbereiter ausgelesen, und die Projektnotiz „Kunde will noch Variante B bis Freitag" zerlegt der Office-Manager in eine terminierte Aufgabe.

**Der konkrete Bauplan (Verkettung).** Die drei laufen bewusst als drei getrennte Szenarien – sie teilen sich kein gemeinsames Ziel, deshalb braucht es keine enge Verkettung, sondern nur ein gemeinsames Gedächtnis. Der Beleg-Workflow: Trigger **Google Drive: Watch Files in a Folder** auf dem Belegfoto-Ordner, dann **Google Drive: Download a File**, dann **OpenAI: Analyze Images (Vision)** mit dem Auslese-Prompt aus Kapitel 7 (JSON). Ein **Router** verzweigt nach Belegtyp (Bewirtung, Material, Sonstiges) – jeder Zweig schreibt mit passendem Buchungskonto ans Buchhaltungstool und legt parallel eine **Notion: Create a Data Source Item**-Nachweis-Kopie an. Content-Manager und Office-Manager schreiben in dieselbe Notion-Datenbank – die Verkettung ist hier das gemeinsame Gedächtnis, nicht ein durchgehender Trigger.

**Beispiel-Stack.** Denker: ChatGPT (aktuelles Modell) mit sorgfältiger Brand-Voice-Datei. Brücke: Make. Gedächtnis: Notion. Vision: ein Vision-fähiges Modell im OpenAI-Modul. Buchhaltung: sevDesk, Lexware oder DATEV.

**Startpunkt & Aufwand.** Starte dort, wo der Schmerz sitzt: Ist die Schuhschachtel das Problem, zuerst der Buchhaltungs-Vorbereiter (Kap. 7), ein halber Tag inkl. Test. Fehlen Aufträge, zuerst der Content-Manager (Kap. 4). Der Office-Manager (Kap. 8) kommt zuletzt.

---

## Blueprint 3 — Der E-Commerce-Betreiber

**Ausgangslage.** Der E-Commerce-Solo-Händler jongliert viele Produkte, viele Kundenanfragen und einen schnellen Markt. Sein Engpass: Produkttexte für viele Artikel zu schreiben ist mühsam, Kundenservice-Anfragen kommen in Massen und immer wieder ähnlich, und er muss Konkurrenz und Trends im Blick behalten.

**Welche Mitarbeiter:**
1. **Mitarbeiter 1 (Content-Manager)** – angepasst auf Produkttexte: aus Stichpunkten werden ansprechende, einheitliche Produktbeschreibungen.
2. **Mitarbeiter 2 (Vertriebs- & Service-Assistent)** – besonders die Service-Seite: wiederkehrende Kundenfragen werden vorsortiert und mit Antwortentwürfen versehen.
3. **Mitarbeiter 3 (Recherche-Analyst)** – beobachtet Wettbewerber und Markttrends.

**So spielen sie zusammen.** Der Recherche-Analyst meldet montags, dass ein Wettbewerber ein neues Produkt bewirbt. Der Händler greift die Idee auf, spricht sie kurz ein – der Content-Manager macht daraus die Produkttexte. Kommen Kundenfragen herein, fängt der Service-Assistent sie ab und beantwortet die wiederkehrenden mit vorbereiteten Entwürfen.

**Der konkrete Bauplan (Verkettung).** Zwei Verkettungen tragen diesen Blueprint. Erstens der Service: Trigger **Gmail: Watch emails** (bzw. **IMAP: Watch emails**), dann **OpenAI: Generate a Completion** mit **Response format = JSON**, das die Anfrage klassifiziert (Lieferstatus / Retoure / Sonstiges). Ein **Router** verzweigt nach Kategorie – jeder Zweig zieht per Suche in **Airtable** die passenden Fakten und baut den Antwortentwurf. Zweitens die Brücke von Recherche zu Content: Der Recherche-Analyst schreibt jeden Fund als Zeile in eine Airtable-Tabelle „Content-Ideen". Ein **zweites Szenario** mit **Airtable: Watch Records** nimmt neue, freigegebene Ideen auf und erzeugt über **OpenAI: Generate a Completion** die Produkttexte. Ein **Iterator** zerlegt dabei mehrere Textvarianten in Einzeldurchläufe.

**Beispiel-Stack.** Denker: ChatGPT (aktuelles Modell). Brücke: Make (EU-Datenzone). Gedächtnis: Airtable. Postfach: Gmail oder IMAP. Vision (für Produktfotos, optional): ein Vision-fähiges Modell im OpenAI-Modul.

**Startpunkt & Aufwand.** Starte mit der Service-Seite von Mitarbeiter 2 (Kap. 5), ein halber bis ganzer Tag. Dann Content-Manager (Kap. 4) für Produkttexte, ein halber Tag. Zuletzt Recherche-Analyst (Kap. 6) als geplanter Wochenlauf.

---

## Blueprint 4 — Der lokale Dienstleister

**Ausgangslage.** Der lokale Dienstleister (Handwerkerin, Physiotherapeut, Kosmetikstudio, Trainer) lebt von Terminen und gutem Ruf. Sein Engpass: Während er beim Kunden oder in der Behandlung ist, kann er nicht ans Telefon und nicht ins Postfach – und verpasst Anfragen, aus denen Termine würden.

**Welche Mitarbeiter (oft reichen zwei):**
1. **Mitarbeiter 2 (Vertriebs- & Kundenservice-Assistent)** – fängt Anfragen auf, beantwortet wiederkehrende Fragen (Öffnungszeiten, Preise, Verfügbarkeit) und schlägt Termine vor. Hier ist der Ausblick auf KI-Sprachagenten (Kap. 5) besonders relevant.
2. **Mitarbeiter 5 (Office-Manager)** – hält die vielen Termine, Rückrufbitten und kleinen Aufgaben zusammen.

**So spielen sie zusammen.** Eine Anfrage kommt herein, während der Dienstleister im Einsatz ist – der Service-Assistent (oder Sprachagent) nimmt sie an, nennt einen freien Termin und bestätigt. Der Office-Manager trägt den Termin ein und legt eine Wiedervorlage „Tag vorher an Material denken" an. Nach dem Termin erinnert er an die Bitte um eine Online-Bewertung.

**Der konkrete Bauplan (Verkettung).** Man arbeitet am saubersten mit zwei entkoppelten Szenarien und der Buchung als Bindeglied. Szenario 1 (Service): Trigger **Gmail: Watch emails**; **OpenAI: Generate a Completion** entwirft die Antwort mit einem Buchungslink zu Calendly/Cal.com. Bucht die Kundin einen Slot, entsteht der Auslöser für den Office-Manager. Szenario 2 (Office): Trigger ist die neue Buchung – über das **Calendly**-Trigger-Modul (**Watch Events**) oder **Notion: Watch Data Source Items**. Dieses zweite Szenario legt per **Google Calendar: Create an Event** den Termin an, schreibt per **Notion: Create a Data Source Item** die Wiedervorlage und plant – zeitversetzt am Tag nach dem Termin – die Bitte um eine Bewertung.

**Beispiel-Stack.** Denker: ChatGPT (aktuelles Modell). Brücke: Make (EU-Datenzone). Gedächtnis: Notion. Kalender/Buchung: Calendly oder Cal.com. Postfach: Gmail oder IMAP. Optional: KI-Sprachagent für die Telefonannahme.

**Startpunkt & Aufwand.** Vertriebs- & Service-Assistent (Kap. 5) zuerst, ein halber bis ganzer Tag. Dann Office-Manager (Kap. 8), ein paar Stunden. Weil es nur zwei Mitarbeiter sind, ist dieser Blueprint der am schnellsten fertige – oft an einem Wochenende komplett.

---

## Die vier Blueprints auf einen Blick

| Blueprint | Mitarbeiter | Startpunkt | Kern-Spezialwerkzeug | Typische Aufbauzeit |
|---|---|---|---|---|
| **1 — Coach / Berater** | 1, 2, 5 | Content-Manager (Kap. 4) | Calendly/Cal.com + Notion-Wiedervorlage | ~1 Wochenende (3 Mitarbeiter) |
| **2 — Freelancer / Kreativer** | 1, 4, 5 | Buchhaltungs-Vorbereiter (Kap. 7) oder Content-Manager (Kap. 4) | Vision (im Denker enthalten) + Buchhaltung (sevDesk/Lexware/DATEV) | ~1–1,5 Tage (3 Mitarbeiter) |
| **3 — E-Commerce-Betreiber** | 1, 2, 3 | Service-Teil von Mitarbeiter 2 (Kap. 5) | Airtable als Produkt-Gedächtnis + Postfach-Anbindung | ~1,5–2 Tage (3 Mitarbeiter) |
| **4 — Lokaler Dienstleister** | 2, 5 | Vertriebs-/Service-Assistent (Kap. 5) | Calendly/Cal.com als Buchungs-Auslöser | ~1 Wochenende (2 Mitarbeiter) |

Die Aufbauzeiten sind Größenordnungen für einen konzentrierten Einstieg, keine Garantien – der erste Mitarbeiter dauert immer am längsten, weil du dich in Make einarbeitest; jeder weitere geht spürbar schneller.

---

## Wie du deinen eigenen Blueprint baust

1. **Finde deinen größten Engpass.** Wo verlierst du am meisten Zeit oder die meisten Chancen? Genau dort setzt dein erster Mitarbeiter an – nicht beim spannendsten, sondern beim schmerzhaftesten Problem.
2. **Starte mit genau einem.** Bau einen einzigen Mitarbeiter, bring ihn zum Laufen, gewinne Vertrauen. Erst wenn der trägt, kommt der nächste.
3. **Lass sie zusammenwachsen.** Hast du zwei, drei am Laufen, beginne, sie zu verbinden – die Anfrage wird zur Wiedervorlage, der Trend zur Content-Idee.

> Alle Datenschutz-Regeln aus Kapitel 3 gelten in jedem Blueprint, sobald echte Kundendaten im Spiel sind.

---

*Ausführliche Erklärung: siehe Kapitel 11 im Buch.*
