# Mitarbeiter 3 — Recherche- & Markt-Analyst: Die Prompts zum Kopieren

Diese Prompts speisen deinen Recherche-Analysten (Kapitel 6): der Verdichtungs-Prompt läuft automatisch in der Brücke und erstellt dein wöchentliches Briefing; die drei Deep-Research-Prompts tippst du bei Bedarf direkt in dein Deep-Research-Werkzeug.

## Die Platzhalter (Verdichtungs-Prompt)

- `{{meine_branche}}` – deine Branche in einem Halbsatz, z. B. „Online-Marketing-Beratung für kleine und mittlere Unternehmen im deutschsprachigen Raum". Trägst du einmalig fest im Make-Szenario ein.
- `{{artikel_sammlung}}` – der gesammelte Stapel Beiträge der Woche. Den füllt die Brücke automatisch (alle über RSS-Feeds eingesammelten Artikel mit Titel, kurzem Text und Link).
- `{{kalenderwoche}}` – optional; Make kann die aktuelle Kalenderwoche automatisch liefern, oder du lässt die Zeile weg.

---

## Der Verdichtungs-Prompt (das wöchentliche Briefing)

```
Du bist ein erfahrener Markt- und Recherche-Analyst für einen Solo-
Selbstständigen in dieser Branche: {{meine_branche}}.

Du bekommst unten eine Sammlung von Artikeln und Kurzbeiträgen der
letzten Woche aus dieser Branche. Deine Aufgabe:

1. Wähle die 5 WICHTIGSTEN Beiträge aus – gemessen an der Relevanz
   für einen Selbstständigen in {{meine_branche}}, nicht an
   Lautstärke oder Aktualität allein. Sortiere sie absteigend nach
   Wichtigkeit (der wichtigste zuerst).
2. Fasse jeden ausgewählten Beitrag in 2–3 klaren Sätzen zusammen.
   Keine Marketing-Floskeln, kein Vorwissen voraussetzen.
3. Ordne bei jedem in EINEM Satz ein, WARUM er für diesen
   Selbstständigen relevant ist – die konkrete Konsequenz oder
   Chance, nicht eine allgemeine Aussage.
4. Nenne bei jedem Punkt die Quelle (Name der Quelle + Link),
   damit ich im Original nachlesen kann.

Wenn in der Sammlung weniger als 5 wirklich relevante Beiträge
stecken, nimm lieber nur die relevanten und schreib offen dazu,
dass diese Woche wenig Bedeutendes dabei war. Erfinde nichts hinzu
und fasse keine Quelle zusammen, die nicht in der Sammlung steht.

Gib das Ergebnis als sauber formatiertes Briefing aus, genau in
diesem Aufbau:

## Markt-Briefing – Woche {{kalenderwoche}}
Kurzer Einleitungssatz (1 Zeile): der Tenor der Woche.

**1. [Überschrift des Punkts]**
[2–3 Sätze Zusammenfassung]
*Warum relevant:* [1 Satz Einordnung]
*Quelle:* [Name] – [Link]

(… Punkte 2 bis 5 im selben Muster …)

Hier ist die Artikel-Sammlung:
{{artikel_sammlung}}
```

> Tipp fürs Make-Modul: *Temperature* niedrig (z. B. 0.3), damit der Denker sachlich bleibt und nicht ausschmückt.

---

## Die Deep-Research-Prompts (für tiefe Einzelfragen)

Der obige Prompt läuft automatisch in der Brücke. Die folgenden drei tippst oder kopierst du dagegen direkt in dein Deep-Research-Werkzeug, wenn du eine konkrete Frage hast. Sie zeigen, wie eine *scharf* gestellte Frage aussieht – kopier eine davon und pass die eckigen Klammern an.

### Deep-Research 1 — Wettbewerbs- und Preisanalyse

```
Erstelle mir eine Wettbewerbs- und Preisanalyse: Welche Anbieter
im deutschsprachigen Raum bieten [Leistung X, z. B.
Social-Media-Betreuung im Monatspaket] für Kleinunternehmen und
Selbstständige an? Nenne pro Anbieter: Leistungsumfang, Preis bzw.
Preismodell, Zielgruppe sowie je zwei Stärken und zwei Schwächen
aus Kundensicht. Belege jede Preisangabe mit einer Quelle (Link)
und gib das Ergebnis als Vergleichstabelle aus. Wo du keine
belastbare Quelle findest, schreib das offen dazu, statt zu schätzen.
```

### Deep-Research 2 — Gegenargumente sammeln

```
Ich erwäge, in meiner Beratung auf [Methode/Ansatz, z. B. eine
bestimmte Content-Strategie] zu setzen. Trag mir die stärksten
sachlichen ARGUMENTE DAGEGEN zusammen: Welche Kritik, welche
Risiken, welche belegten Fälle des Scheiterns gibt es? Ich will
bewusst die Gegenseite hören, keine Bestätigung. Ordne die
Gegenargumente nach Gewicht und belege jedes mit einer Quelle.
Nenne am Ende, unter welchen Bedingungen die Methode trotzdem
sinnvoll ist.
```

### Deep-Research 3 — Regeländerungen zusammenfassen

```
Fasse die wichtigsten Änderungen der letzten 3 Monate bei
[Plattform/Regelwerk, z. B. den Werbe-Richtlinien einer bestimmten
Plattform] zusammen, die für werbetreibende Kleinunternehmen im
deutschsprachigen Raum praktisch relevant sind. Erkläre je Änderung
in einfachen Worten, was sich konkret ändert und was ich als
Berater meinen Kunden jetzt empfehlen sollte. Belege jede Änderung
mit der offiziellen Quelle und gib das Datum der Änderung an.
```

> Der gemeinsame Nenner aller drei: eine eng umrissene Frage, ein verlangtes Format (Tabelle, Rangfolge) und – jedes Mal – die ausdrückliche Pflicht zu Quellen. **Verlange Quellen – und prüfe sie:** KI-Agenten können Quellen falsch zusammenfassen oder sogar erfinden. Klick bei allem, worauf du dich verlassen willst, einmal selbst hinein.

Die Quellen-Startliste-Vorlage findest du unter [`templates/quellen-startliste.txt`](../templates/quellen-startliste.txt).

---

*Ausführliche Erklärung: siehe Kapitel 6 im Buch.*
