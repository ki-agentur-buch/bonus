# Für Technik-Interessierte — n8n-Vorlagen (optional)

> **Erst mal wichtig — für alle, die dieses Buch als Nicht-Techniker lesen:**
> **Du brauchst diesen Ordner nicht.** Gar nicht. Der einfache, empfohlene Weg steht im Buch (Kapitel 4–8) und im Ordner `make-szenarien/` – mit Make, ganz ohne Server, ohne Kommandozeile. Dieser Ordner hier ist ein **Extra für Leute, die ohnehin gern selbst hosten** und das Automatisierungs-Tool **n8n** nutzen. Wenn dir „n8n“, „selbst hosten“ oder „JSON importieren“ nichts sagt: einfach überspringen, dir entgeht nichts.

---

## Warum es hier n8n-Vorlagen gibt (aber keine Make-Datei)

n8n ist die **Open-Source-Alternative** zu Make: kostenlos, selbst hostbar, volle Datenhoheit. Sein Workflow-Format ist **offenes, stabiles JSON** – anders als bei Make lässt es sich zuverlässig exportieren und wieder importieren. Deshalb liegen hier **echte, importierbare Vorlagen** (bei Make wäre eine „von außen“ gebaute Datei nicht verlässlich importierbar – siehe Erklärung in `make-szenarien/README.md`).

## Was hier liegt

| Datei | Was sie tut | Entspricht |
|---|---|---|
| `n8n-recherche-analyst.json` | Liest montags RSS-Feeds, lässt eine KI daraus ein wöchentliches Markt-Briefing schreiben, mailt es dir | Mitarbeiter 3, Kapitel 6 |

*(Weitere Vorlagen können folgen – die Modul-für-Modul-Anleitungen aller fünf Mitarbeiter stehen in `make-szenarien/` und lassen sich 1:1 auf n8n übertragen.)*

## So importierst du eine Vorlage (in 3 Schritten)

1. In n8n oben rechts auf **⋯ (Menü)** → **Import from File** (oder auf der Workflow-Übersicht **Import**).
2. Die `.json`-Datei aus diesem Ordner auswählen. Der Workflow erscheint fertig verdrahtet auf der Fläche.
3. **Anpassen, bevor du startest** (die Vorlage nutzt Platzhalter):
   - **RSS-Quelle lesen:** die Beispiel-URL durch deinen echten Feed ersetzen. Für weitere Quellen den Node kopieren.
   - **KI: Briefing schreiben:** eine **OpenAI-Credential** hinterlegen (dein API-Schlüssel). Modell ggf. auf ein aktuelles, günstiges Modell setzen.
   - **Briefing per Mail:** eine **SMTP-Credential** hinterlegen; Absender-/Empfänger-Adresse eintragen.
4. Mit **Execute Workflow** einmal testen, dann aktiv schalten.

> **Hinweis zu Credentials:** Aus Sicherheitsgründen sind in der Vorlage **keine** Zugangsdaten enthalten (das ist auch der n8n-Standard beim Export). Du legst deine eigenen OpenAI- und SMTP-Zugänge in n8n unter *Credentials* an – die Nodes greifen dann automatisch darauf zu.

## Kein Docker-Setup hier — mit Absicht

Ein fertiges Docker-Compose für lokales Hosting liegt bewusst **nicht** bei: Wer n8n oder ein lokales LLM (→ Ollama) selbst hostet, hat meist schon eine bevorzugte Einrichtung, und die offiziellen Anleitungen (n8n-Docs, Ollama-Website) sind aktueller als alles, was ein Buch mitdrucken könnte. Für den **einfachen** lokalen KI-Weg ohne Docker beschreibt **Kapitel 8** den Klick-Installer-Weg (Ollama-App + AnythingLLM) – das ist für die allermeisten die bessere Wahl.
