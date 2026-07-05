# Mitarbeiter 4 — Buchhaltungs-Vorbereiter: Der Prompt zum Kopieren

> **Hinweis vorab:** Dieses Kapitel hilft dir, die *Vorbereitung* deiner Buchhaltung zu automatisieren. Es ist **keine Steuerberatung** und ersetzt weder deinen Steuerberater noch eine ordnungsgemäße Buchführung. Der Eigenbau bereitet vor – die revisionssichere Buchführung (GoBD) gehört in ein zertifiziertes Tool und in die Hände deines Steuerberaters.

Dieser Prompt bildet das Herzstück des Foto-Zweigs (Kapitel 7): Deine Brücke schickt ihn zusammen mit dem Belegbild an einen Denker mit Bildverständnis (Vision-KI). Entscheidend ist das strikte Ausgabeformat: Der Denker soll **kein** Fließtext-Geplauder liefern, sondern ausschließlich ein sauberes JSON mit fest benannten Feldern.

## Der Platzhalter

- `{{beleg_bild}}` – das Foto oder die PDF-Seite des Belegs. **Wichtig:** Das Bild wird nicht als Text in den Prompt geschrieben. Im Make-Modul **OpenAI: Analyze Images (Vision)** hängst du die Datei in das eigene Bild-Feld (gemappt aus dem Download-Modul). Der Prompt unten ist die *Text*-Anweisung dazu; die letzte Zeile `{{beleg_bild}}` kannst du als Erinnerung stehen lassen oder streichen.

---

## Der Auslese-Prompt (Vision-KI)

```text
Du bist ein sorgfältiger Buchhaltungs-Assistent für einen Solo-
Selbstständigen im deutschsprachigen Raum. Deine Aufgabe ist es,
aus dem beigefügten Belegbild die buchhaltungsrelevanten Daten
präzise auszulesen.

Analysiere den Beleg auf dem Bild und gib die Daten AUSSCHLIESSLICH
als JSON-Objekt mit exakt diesen Feldern zurück – keine Erklärung,
kein Fließtext, kein Markdown drumherum:

{
  "lieferant": "Name des Händlers/Lieferanten, so wie er auf dem Beleg steht",
  "datum": "Belegdatum im Format JJJJ-MM-TT",
  "brutto_betrag": "Gesamtbetrag inkl. MwSt. als Zahl mit Punkt als Dezimaltrennzeichen, z. B. 47.90",
  "netto_betrag": "Betrag ohne MwSt. als Zahl, falls ausgewiesen oder berechenbar, sonst null",
  "steuersatz": "enthaltener MwSt.-Satz in Prozent als Zahl, z. B. 19, 7 oder 0 (bei steuerfreien Belegen), sonst null",
  "steuerbetrag": "ausgewiesener MwSt.-Betrag als Zahl, sonst null",
  "kategorie": "beste passende Ausgabenkategorie aus: Reisekosten, Bewirtung, Bürobedarf, Software/Abos, Ausrüstung, Kfz/Tanken, Telekommunikation, Fortbildung, Sonstiges",
  "waehrung": "Währung als Kürzel, z. B. EUR, CHF",
  "konfidenz": "hoch, mittel oder niedrig"
}

Regeln:
- Rechne nichts unnötig um. Wenn ein Wert nicht eindeutig auf dem
  Beleg steht und sich auch nicht sicher berechnen lässt, setze ihn
  auf null.
- Setze "konfidenz" auf "niedrig", sobald du bei irgendeinem der
  Kernfelder (Betrag, Datum, Lieferant) unsicher bist – etwa weil
  der Beleg verschmiert, unscharf, abgeschnitten oder schwer lesbar
  ist. Rate im Zweifel NICHT, sondern markiere lieber Unsicherheit.
- Gib nur das JSON zurück, nichts sonst.

Belegbild: {{beleg_bild}}
```

---

## Zwei Arten von Belegen

Dein Workflow behandelt zwei Arten von Belegen unterschiedlich:

- **Papierbelege und Bild-/PDF-Rechnungen** (Kassenbon, eingescannte Rechnung) → Vision-KI liest sie mit dem Prompt oben aus (Zweig A).
- **Echte E-Rechnungen** (XRechnung/ZUGFeRD) → werden direkt als strukturierte Daten übernommen, ohne Umweg über ein Foto (Zweig B). Merke: Was schon ein Datensatz ist, fotografiert man nicht.

## Zweifelsfall-Markierung

Steht `konfidenz` auf `niedrig`, sollte deine Brücke die Zeile in der Belegtabelle zusätzlich kennzeichnen (z. B. „Prüfen: ja"). So werden unsichere Auslesungen sichtbar markiert, statt still durchzurutschen – genau die Ausreißer, die du kontrollierst.

## Datenschutz

Belege enthalten oft personenbezogene Daten, und die KI muss den ganzen Beleg sehen. Deshalb gilt hier die **Geschäfts-Variante mit AVV und EU-Datenregion** (Kapitel 3) nicht als Kür, sondern als Pflicht.

Die passende Belegtabellen-Struktur findest du unter [`templates/beleg-tabelle.txt`](../templates/beleg-tabelle.txt).

---

*Ausführliche Erklärung: siehe Kapitel 7 im Buch.*
