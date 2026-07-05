# Interner Wissens-Chatbot (RAG): Die Anweisung zum Kopieren

Der Wissens-Chatbot ist der letzte Ausbauschritt des Office-Managers (Kapitel 8): ein Chatfenster, hinter dem nicht das Allgemeinwissen von ChatGPT steckt, sondern *deine* Dokumente – dein QM-Handbuch, deine Prozessbeschreibungen, deine FAQ-Sammlung, deine Angebots- und Preisregeln.

## Das Konzept: RAG

Der Mechanismus heißt **RAG** („retrieval-augmented generation", sinngemäß „Antworten mit vorherigem Nachschlagen"). Er funktioniert in zwei Schritten:

1. **Nachschlagen (Retrieval):** Das System durchsucht deine Dokumente und holt die zwei, drei Passagen heraus, die zur Frage passen.
2. **Antworten (Generation):** Der Denker formuliert aus *genau diesen* Passagen eine Antwort – und nennt idealerweise die Quelle.

Der entscheidende Gewinn: Die Antwort ist an deine Dokumente *gebunden*. Ein gut eingerichteter Wissens-Chatbot sagt „das steht nicht in den Unterlagen", statt zu raten.

---

## Die Custom-GPT-Anweisung (Weg B / Cloud)

Wenn du bei null anfängst, ist ein **Custom GPT** in einem ChatGPT-Business/Team-Abo der einfachste Weg: Du lädst deine Handbuch-Dokumente hoch und gibst dem Bot diese Anweisung:

```
Antworte nur auf Basis der hochgeladenen Dokumente; wenn etwas nicht drinsteht, sag das.
```

In etwa 15 Minuten steht ein interner Frage-Antwort-Bot – rein intern für dich und dein Team. So bleibt er an dein Wissen gebunden und rät nicht.

---

## Zwei Wege – und die ehrliche Wahl dazwischen

Die Grundsatzfrage lautet: **Sollen deine Dokumente das Haus verlassen oder nicht?**

**Weg A — Selbst gehostet im eigenen Netz (der Datenschutz-Weg).**
Die komplette KI läuft auf einem Rechner in deinem Büro. Kein Dokument, keine Frage verlässt jemals dein Haus. Du brauchst zwei kostenlose Programme:
- **Ollama** – der „Motor": lässt ein KI-Sprachmodell lokal laufen (z. B. `qwen3:8b` oder Gemma 3).
- **AnythingLLM** – das „Gesicht": eine Oberfläche, in die du per Drag-and-drop deine Dokumente (PDF, Word, Excel, PowerPoint) ziehst. Sie übernimmt das RAG-Nachschlagen automatisch.

**Weg B — In der Cloud (der Bequemlichkeits-Weg).**
- Bei Microsoft 365: **Copilot Studio** (zapft SharePoint/OneDrive an).
- Bei null: **Custom GPT** (Anweisung oben) oder für ein Website-Widget ein No-Code-Dienst wie Chatbase.

> **Datenschutz-Faustregel:** Sind deine Dokumente vertraulich (Kundendaten, Interna) → **Weg A** (selbst gehostet). Geht es um allgemeines Prozesswissen ohne Personenbezug → **Weg B** (Cloud). Bei Cloud-Diensten mit personenbezogenen Daten gelten die drei Leitplanken aus Kapitel 3: Geschäfts-Variante mit AVV, EU-Datenverarbeitung, sensible Passagen gar nicht erst hochladen.

---

## So fühlt sich das Ergebnis an

In die Wissensbasis ist das QM-Handbuch eines kleinen Handwerksbetriebs eingelesen. Ein neuer Mitarbeiter fragt:

```
Frage: Ein Kunde reklamiert eine Leistung nach 5 Wochen.
Wie ist unser Vorgehen?
```

```
Antwort: Laut eurem QM-Handbuch (Abschnitt 6.3 „Reklamations-
bearbeitung") gilt: Reklamationen werden binnen 3 Werktagen
schriftlich bestätigt. Bei einer Meldung nach mehr als 4 Wochen
wird zunächst der Leistungsnachweis geprüft (Abschnitt 6.3.2);
die gesetzliche Gewährleistung bleibt davon unberührt. Zuständig
ist die Projektleitung, im Vertretungsfall das Büro.

Quelle: QM-Handbuch, Abschnitt 6.3 / 6.3.2
```

---

*Ausführliche Erklärung: siehe Kapitel 8 im Buch.*
