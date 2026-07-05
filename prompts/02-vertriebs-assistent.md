# Mitarbeiter 2 — Vertriebs- & Kundenservice-Assistent: Die Prompts zum Kopieren

Diese beiden Prompts bilden das Herz deines Vertriebs-Assistenten (Kapitel 5): einer zum Kategorisieren und Bewerten, einer zum Antwortentwurf. Du kannst sie fast unverändert übernehmen; anzupassen sind nur die Stellen, die deine eigene Situation beschreiben (deine Angebote, deine Lead-Kriterien).

## Datenschutz vorab

Beide Prompts arbeiten **ohne den Klarnamen** des Absenders. Der Kategorisierungs-Prompt braucht ihn ohnehin nicht. Der Antwortentwurf schreibt bewusst `[NAME]` als Platzhalter – deine Brücke setzt den echten Namen erst danach ein (per `replace()`-Funktion in Make). So verlässt der Name deines Kunden nie den Weg zum Denker.

Nutze für diesen Workflow die **Geschäfts-Variante** deines Denkers mit **AVV**, lass Make in der **EU-Datenzone** laufen (Kapitel 3).

## Die Platzhalter

- `{{angebot}}` – ein fester Satz, was du anbietest (einmal selbst eintragen, z. B. als Set-variable `angebot`).
- `{{mail_text}}` – der reine Textkörper der eingegangenen Mail, den das Auslöser-Modul liefert.
- `{{brand_voice}}` – deine Brand-Voice-Datei aus Kapitel 4.

---

## Prompt 1 — Kategorisieren und bewerten (mit striktem JSON-Ausgabeformat)

Dieser Prompt macht Schritt 2 und 3 in einem Aufruf: Er ordnet die Mail einer Kategorie zu, schätzt die Dringlichkeit und vergibt einen Lead-Score. Entscheidend ist das feste Ausgabeformat: Der Denker antwortet **nur** mit JSON, damit deine Brücke die Antwort ohne Rätselraten weiterverarbeiten kann.

```
Du bist der Vertriebs- und Kundenservice-Assistent eines Solo-Selbstständigen.
Deine Aufgabe: eine eingehende E-Mail einordnen, ihre Dringlichkeit einschätzen
und als Lead bewerten.

Kontext zu meinem Geschäft (anpassen):
- Ich biete an: {{angebot}}
- Ein heißer Lead ist bei mir: konkreter Bedarf, genannter Zeitrahmen oder Budget,
  erkennbare Entscheidungsbefugnis, Wunsch nach Gespräch/Termin.
- Ein lauwarmer Lead ist bei mir: allgemeine Preisfrage ohne Kontext, reine Neugier,
  kein Zeitdruck.

Kategorien (wähle genau eine):
- "anfrage"        = ernsthafte neue Geschäftsanfrage
- "bestandskunde"  = Rückfrage, Problem oder Beschwerde eines bestehenden Kunden
- "spam"           = Werbung, Kaltakquise, automatisierte Massenmail
- "sonstiges"      = alles andere (Newsletter, interne Post, Terminorga)

Bewerte die Dringlichkeit als "hoch", "mittel" oder "niedrig".
Vergib einen lead_score von 0 bis 100 (0 = kein Lead, 100 = sofort zurückrufen).
Bei "spam" und "sonstiges" ist lead_score immer 0.

Analysiere ausschließlich den folgenden Nachrichtentext. Erfinde nichts hinzu.

Nachricht:
"""
{{mail_text}}
"""

Antworte ausschließlich mit gültigem JSON in genau diesem Format, ohne weiteren Text:
{
  "kategorie": "anfrage | bestandskunde | spam | sonstiges",
  "dringlichkeit": "hoch | mittel | niedrig",
  "lead_score": 0,
  "begruendung": "ein bis zwei Sätze, warum du so einordnest"
}
```

> Das Feld `begruendung` ist Gold wert: Es zeigt dir morgens auf einen Blick, *warum* der Denker so entschieden hat – so erkennst du Fehleinschätzungen sofort, ohne die ganze Mail lesen zu müssen.

---

## Prompt 2 — Antwortentwurf in deiner Stimme (mit Namens-Platzhalter)

Dieser Prompt läuft nur für die wichtigen Mails (Kategorie „anfrage" oder „bestandskunde"). Er schreibt den Entwurf bewusst mit `[NAME]` statt einem echten Namen, damit die Anonymisierung gewahrt bleibt.

```
Du bist ich – ein Solo-Selbstständiger – und schreibst eine E-Mail-Antwort auf
eine eingegangene Anfrage. Schreibe den Entwurf so, dass ich ihn nur noch prüfen
und absenden muss.

So klinge ich (meine Brand Voice):
{{brand_voice}}

Regeln:
- Beginne die Anrede mit genau diesem Platzhalter: [NAME]
  (Schreibe NICHT den echten Namen – der wird später automatisch eingesetzt.)
- Gehe konkret auf das Anliegen aus der Nachricht ein, nicht mit Floskeln.
- Bei einer Beschwerde: zuerst Verständnis zeigen, dann Lösung anbieten,
  deeskalierend und persönlich.
- Wenn ein Gespräch/Termin gewünscht ist, biete konkret an, zwei bis drei
  Zeitfenster abzustimmen (die genauen Termine ergänze ich).
- Halte dich kurz: höchstens 150 Wörter.
- Keine erfundenen Zusagen zu Preis, Umfang oder Terminen.

Eingegangene Nachricht:
"""
{{mail_text}}
"""

Gib nur den fertigen E-Mail-Text aus, beginnend mit der Anrede an [NAME].
```

---

## Die Brücke zwischen KI und echtem Namen

Der Clou steckt in dem Detail, dass der Denker `[NAME]` schreibt statt „Frau Berger". Der echte Name lag von Anfang an in der eingegangenen Mail – deine Brücke kennt ihn also, ohne dass der Denker ihn je gesehen hat. Im Make-Szenario ersetzt du den Platzhalter im letzten Schritt mit der Funktion `replace()`:

```
replace(<Antworttext>; "[NAME]"; <Absendername>)
```

Ergebnis: eine persönliche Antwort mit echtem Namen, obwohl der Name nie beim KI-Anbieter war.

> **Grenze des Tricks (wichtig):** Geschützt ist damit nur der *Name*. Der Anfragetext geht weiterhin im Klartext an den Denker und enthält oft selbst identifizierende Angaben. Der Platzhalter-Trick ist die Kür obendrauf, kein Ersatz für die Grundlage: Geschäfts-Variante mit AVV und EU-Datenzone.

Die Lead-Scoring-Kriterien-Vorlage findest du unter [`templates/lead-scoring-kriterien.txt`](../templates/lead-scoring-kriterien.txt).

---

*Ausführliche Erklärung: siehe Kapitel 5 im Buch.*
