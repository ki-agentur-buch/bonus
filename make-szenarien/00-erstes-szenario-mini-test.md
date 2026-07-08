# Dein allererstes Make-Szenario — der 10-Minuten-Mini-Test

*Bevor du einen kompletten Mitarbeiter baust, dieser kleine Test: Er beweist dir, dass Make und eine KI zusammenspielen – mit möglichst wenig Setup. Wenn das läuft, läuft alles andere auch.*

**Was das Szenario tut:** Du drückst „Run once“, ein KI-Modul schreibt einen kurzen Text, und Make schickt dir das Ergebnis per E-Mail. Ein Auslöser, ein Denker, eine Ausgabe – fertig.

---

## Voraussetzung: der KI-Schlüssel (ehrlich vorab)

Das OpenAI-Modul in Make braucht einen **OpenAI-API-Schlüssel**. Der ist **nicht Teil des kostenlosen ChatGPT-Kontos** und läuft über Guthaben (Pay-as-you-go). **Aber:** Ein einzelner Test kostet Bruchteile eines Cents, und OpenAI verlangt nur ein kleines Mindestguthaben (i. d. R. ab ~5 $). Für ernsthaftes Arbeiten brauchst du diesen Schlüssel ohnehin.

> **Du willst (noch) kein Guthaben aufladen?** Ganz unten steht **Variante B – 100 % kostenlos** ohne OpenAI (mit einem Gratis-Modell). Fang ruhig damit an, wenn du erst nur „fühlen“ willst, dass Make funktioniert.

---

## Variante A — mit OpenAI (der spätere Standard-Weg)

### Schritt 0 — API-Schlüssel holen (einmalig)
1. Gehe zu `platform.openai.com` → einloggen (dein ChatGPT-Login funktioniert).
2. Links **API keys** → **Create new secret key** → Namen vergeben (z. B. „Make“) → **kopieren** (du siehst ihn nur einmal!).
3. Unter **Billing** ein kleines Guthaben aufladen, falls noch keins da ist.

### Schritt 1 — neues Szenario anlegen
1. In Make links auf **Scenarios** → **Create a new scenario** (Button oben rechts).
2. Du siehst eine leere Fläche mit einem großen Kreis mit **+** in der Mitte. Klick drauf.

### Schritt 2 — das KI-Modul einsetzen
1. Such im Suchfeld nach **OpenAI** → wähle die App **OpenAI (ChatGPT, Sora, Whisper)**.
2. Wähle die Aktion **Generate a completion** (früher „Create a Completion“).
3. **Connection → Add:** Hier fügst du deinen API-Schlüssel aus Schritt 0 ein. (Achte bei „Environment“/Region auf die passende Auswahl.)
4. Einstellungen:
   - **Model:** ein günstiges aktuelles Modell (z. B. ein „mini“/„nano“-Modell reicht für den Test).
   - **Messages → Add item:** Role = `user`, Content =
     `Schreibe einen freundlichen Zweizeiler, der mir gratuliert, dass mein erstes Make-Szenario läuft.`
5. Rechts unten **OK**.

### Schritt 3 — das Ergebnis an dich mailen
1. Klick rechts am OpenAI-Modul auf den kleinen Anfasser → **Add another module**.
2. Such nach **Email** → Aktion **Send an email**.
   - *(Beim ersten Mal fragt Make nach einer E-Mail-Verbindung: entweder dein Gmail/Outlook verbinden oder Makes eingebauten Mailversand nutzen – dem Assistenten folgen.)*
3. Einstellungen:
   - **To:** deine eigene E-Mail-Adresse.
   - **Subject:** `Mein erstes Make-Szenario läuft 🎉`
   - **Content:** Klick ins Feld → in der Feld-Liste erscheint das OpenAI-Modul → wähle **Result** (bzw. `choices[] → message → content`). Dadurch landet die KI-Antwort im Mailtext.
4. **OK**.

### Schritt 4 — testen
1. Unten links **Run once** klicken.
2. Beide Module bekommen einen grünen Haken, Zahlen erscheinen (= erfolgreiche Durchläufe).
3. Schau in dein Postfach – dort liegt die KI-generierte Mail. **Geschafft.**

---

## Variante B — 100 % kostenlos (ohne OpenAI-Guthaben)

Willst du erst gar kein Geld anfassen, ersetze in Schritt 2 das OpenAI-Modul durch einen Gratis-Weg:

- **Einfachster Ersatz:** Nutze statt des KI-Moduls ein **Tools → Set variable**-Modul mit einem festen Text – dann testest du nur die Make-Mechanik (Auslöser → Ausgabe → Mail). Das kostet nichts und zeigt dir das Zusammenspiel.
- **Mit echter KI, gratis:** Es gibt KI-Anbieter mit kostenlosem Kontingent (z. B. Google Gemini mit Gratis-API-Stufe, oder ein lokales Modell über → Ollama, das du per Webhook anbindest). Das ist etwas mehr Einrichtung – für den allerersten „Funktioniert-Make?“-Test reicht der Set-variable-Weg.

---

## Wenn der Mini-Test läuft: die nächsten Schritte

Du hast jetzt bewiesen, dass Make + KI zusammenspielen. Jetzt lohnt sich der erste echte Mitarbeiter:

- **Content-Manager (Kapitel 4):** Sprachnotiz/Text → Blogartikel + LinkedIn-Posts + Newsletter.
- **Vertriebs-Assistent (Kapitel 5):** E-Mails automatisch kategorisieren + Antwortentwurf.

Die vollständigen Bauanleitungen Modul für Modul stehen in `make-szenarien/README.md` und ausführlich in den jeweiligen Kapiteln.

> **Free-Tarif-Grenzen im Blick:** Der kostenlose Make-Tarif erlaubt **2 aktive Szenarien** und ~**1.000 Credits/Monat** (jeder Modulschritt = 1 Credit). Zum Lernen und für 1–2 Mitarbeiter reicht das. Für den Dauerbetrieb mit allen fünf Mitarbeitern brauchst du irgendwann den Core-Tarif (ab ~10 €/Monat).
