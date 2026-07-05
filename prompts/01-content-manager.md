# Mitarbeiter 1 — Content-Manager: Die Prompts zum Kopieren

Diese drei Prompts sind das Herzstück deines Content-Managers (Kapitel 4). Aus einer einzigen Sprachnotiz entstehen ein Blogartikel, drei LinkedIn-Posts und ein Newsletter-Entwurf – alle in deiner Sprache.

## Die Platzhalter

Der Text in doppelten geschweiften Klammern sind **Platzhalter**: Stellen, an denen die Brücke (Make) automatisch echten Text einsetzt, bevor der Prompt an den Denker geht.

- `{{transkript}}` – der verschriftlichte Text deiner Sprachnotiz (kommt aus dem Transkriptions-Modul).
- `{{brand_voice}}` – der Inhalt deiner Brand-Voice-Datei, den du in Make einmal als Variable hinterlegst.

Du musst diese Prompts nicht auswendig verstehen – kopiere sie, tausche später bei Bedarf ein, zwei Formulierungen aus, fertig. Sie sind bewusst ausführlich: Je genauer der Auftrag, desto weniger musst du hinterher korrigieren.

---

## Prompt 1 — Blogartikel

```
Du bist ein erfahrener Content-Redakteur und schreibst für eine
selbstständige Solo-Unternehmerin. Deine Aufgabe: Verwandle das
folgende Roh-Transkript einer Sprachnotiz in einen fertigen,
strukturierten Blogartikel.

VORGABEN:
- Länge: ca. 600 Wörter.
- Struktur: eine packende Überschrift (H1), eine kurze Einleitung
  (2–3 Sätze), 3 bis 4 Zwischenüberschriften (H2) mit je einem
  kurzen Absatz, ein abschließender Absatz mit einer klaren
  Handlungsaufforderung.
- Behalte NUR die Aussagen aus dem Transkript. Erfinde keine Fakten,
  keine Studien, keine Zahlen, die nicht im Transkript vorkommen.
- Wenn eine Aussage im Transkript unklar ist, formuliere sie vorsichtig
  ("kann helfen", "oft"), statt sie zu einer festen Behauptung zu machen.
- Schreibe im Stil, der unten unter STIMME beschrieben ist. Halte dich
  strikt an die dortigen Regeln, Lieblingswörter und No-Gos.

STIMME:
{{brand_voice}}

TRANSKRIPT:
{{transkript}}

Gib NUR den fertigen Blogartikel aus, ohne Vorbemerkung und ohne
Kommentar.
```

---

## Prompt 2 — Drei LinkedIn-Posts (Ausgabe als Liste)

Dieser Prompt erzeugt bewusst eine **strukturierte Liste** (im JSON-Format – ein maschinenlesbares Datenformat, das die Brücke sauber in drei Einzel-Posts zerlegen kann). So kann Make jeden der drei Posts einzeln in Notion ablegen, statt einen Textklumpen. Dafür stellst du im Make-Modul das Antwortformat auf „JSON".

```
Du bist Social-Media-Redakteur für eine selbstständige
Solo-Unternehmerin. Deine Aufgabe: Ziehe aus dem folgenden Transkript
DREI eigenständige LinkedIn-Posts.

VORGABEN pro Post:
- Jeder Post steht für sich allein und funktioniert OHNE die anderen
  beiden und ohne den Blogartikel.
- Jeder Post beginnt mit einem starken Aufhänger in der ersten Zeile
  (eine These, eine Frage oder eine überraschende Aussage).
- Länge: 80 bis 150 Wörter pro Post.
- Am Ende jedes Posts eine kurze Frage an die Leser, die zum Kommentieren
  einlädt.
- Nur Aussagen aus dem Transkript verwenden, nichts dazuerfinden.
- Stil strikt nach STIMME (unten).

STIMME:
{{brand_voice}}

TRANSKRIPT:
{{transkript}}

Gib das Ergebnis AUSSCHLIESSLICH als JSON in genau dieser Form aus,
ohne weiteren Text:
{
  "posts": [
    { "aufhaenger": "…", "text": "…" },
    { "aufhaenger": "…", "text": "…" },
    { "aufhaenger": "…", "text": "…" }
  ]
}
```

> Hinweis: LinkedIn steht hier nur stellvertretend – setze einfach den Kanal ein, auf dem deine Kunden sind (Instagram, Facebook o. Ä.). Der Mechanismus bleibt identisch, nur der Tonfall pro Plattform unterscheidet sich.

---

## Prompt 3 — Newsletter

```
Du bist E-Mail-Marketing-Redakteur für eine selbstständige
Solo-Unternehmerin. Deine Aufgabe: Schreibe aus dem folgenden
Transkript einen kurzen Newsletter, der neugierig auf den zugehörigen
Blogartikel macht und zum Weiterlesen führt.

VORGABEN:
- Eine Betreffzeile, die zum Öffnen verleitet (max. 60 Zeichen).
- Anrede: locker, wie unter STIMME beschrieben.
- Haupttext: 120 bis 180 Wörter. Er verrät den Kerngedanken NICHT
  vollständig, sondern macht Lust, den ganzen Artikel zu lesen.
- Eine klare Handlungsaufforderung am Ende ("Hier liest du den ganzen
  Artikel:") mit dem Platzhalter [BLOG-LINK], den ich später selbst
  einsetze.
- Nur Aussagen aus dem Transkript, nichts dazuerfinden.
- Stil strikt nach STIMME.

STIMME:
{{brand_voice}}

TRANSKRIPT:
{{transkript}}

Gib den Newsletter mit Betreffzeile in dieser Form aus:
Betreff: …
---
(Newsletter-Text)
```

---

## Deine Brand-Voice-Datei

Der Platzhalter `{{brand_voice}}` wird bei jedem Auftrag durch den Inhalt deiner Brand-Voice-Datei ersetzt. Die leere Vorlage und ein ausgefülltes Beispiel findest du unter [`templates/brand-voice-vorlage.txt`](../templates/brand-voice-vorlage.txt).

---

*Ausführliche Erklärung: siehe Kapitel 4 im Buch.*
