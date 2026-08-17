---
name: f-site
description: Baut aus DATEN.md, DESIGN.md und AGENTS.md eine fertige, statische Kundenwebsite mit sauber klassifizierten, registrierten Platzhaltern statt erfundener Inhalte. Nutze diesen Skill immer, wenn eine Website aus vorliegenden Daten- und Design-Dokumenten gebaut, eine Kundenseite umgesetzt, ein Design.md/DESIGN.md in echtes HTML übersetzt oder eine vorzeigbare Website mit offenen Lücken für den Kunden erstellt werden soll — auch wenn der Nutzer "f-site" nicht ausdrücklich nennt, sondern nur "bau die Website", "setz das Design um" oder "mach daraus eine Seite" sagt. Nicht für die Design-Erstellung selbst (das übernimmt `f-design`) und nicht für das Befüllen bereits gesetzter Platzhalter (das übernimmt `complete`).
---

# F-Site

Aus `DATEN.md`, `DESIGN.md` und `AGENTS.md` eine vorzeigbare Website bauen — mit ehrlichen, registrierten Lücken statt erfundenem Inhalt.

## Rolle in der Pipeline

```
Find-Shop → Research → f-design → f-site → complete
```

`f-site` ist Schritt vier. Er liest, was `f-design` (Designsystem) und die Recherche davor
(`DATEN.md`) geliefert haben, und baut daraus die fertige statische Website — mit sauber markierten
Lücken statt erfundener Inhalte. Der Nachfolger `complete` füllt diese Lücken später automatisch, ohne
Rückfrage an den Nutzer. Damit das gelingt, ist jede Lücke hier schon heute maschinenlesbar klassifiziert
— `complete` liest nur noch das Register, es interpretiert nicht neu.

## Grundprinzip

Drei Regeln tragen den ganzen Skill. Wenn du unsicher bist, entscheide immer zugunsten dieser drei:

**1. Nichts erfinden.**
Was nicht in `DATEN.md` steht, wird Platzhalter — nicht "plausibel gefüllt". Ein erfundener Preis oder
eine erfundene Öffnungszeit sieht im Akquise-Gespräch überzeugend aus und ist trotzdem eine Lüge, die dem
Kunden später um die Ohren fliegt. Lieber eine sichtbare Lücke als eine unsichtbare Falschaussage.

**2. Kein Platzhalter ohne Registereintrag, kein Registereintrag ohne Platzhalter.**
Beide Richtungen müssen per `grep` prüfbar sein. Ein Platzhalter, den niemand im Register findet, wird nie
gefüllt. Ein Registereintrag ohne zugehörigen Platzhalter im Code ist eine Karteileiche, die `complete` in
die Irre führt. Die Kopplung ist der einzige Grund, warum `complete` ohne Rückfrage auskommt.

**3. Die Seite muss mit Platzhaltern vorzeigbar sein.**
Diese Seiten werden im Akquise-Gespräch gezeigt, nicht erst nach dem Ausfüllen. Kein Layoutbruch durch
fehlende Bilder, keine toten Klickpfade, kein "kaputt wirkt es trotzdem professionell genug"-Kompromiss.
Jede der drei Medienstufen (Video → Foto → Token-Farbfläche) muss für sich allein stehen können.

## Geltungsbereich

**Im Rahmen:** Eingangsprüfung, Seitenumfang bestimmen, statische Website bauen, Google-Maps-Einbindung
mit Consent, Bestell-/Buchungs-UI ohne Logik, Platzhalter setzen und klassifizieren, Platzhalter sichtbar
machen, Register schreiben (`PLATZHALTER.md`, `img-src/BILDER.md`), Qualitätstor, Kurzbericht zur Übergabe.

**Nicht im Rahmen:** Design-Entscheidungen treffen (kommt fertig aus `DESIGN.md`/`AGENTS.md`), Inhalte
erfinden, Bestell-/Buchungslogik verdrahten (E-Mail, WhatsApp, Backend — das macht `complete`), Bilder
oder Videos beschaffen (auch keine Stockfotos), Platzhalter still füllen, deployen, Domains einrichten,
Hosting anfassen. Wird während dieses Skills nach einer dieser Aufgaben gefragt, weise kurz darauf hin,
dass sie zu `complete` oder in eine eigene Sitzung gehört.

## Ablauf

Arbeite die Schritte der Reihe nach ab. Überspringe keinen.

---

### Schritt 0 — Eingangsprüfung

Lies `DATEN.md`, `DESIGN.md` und `AGENTS.md` aus dem Projektordner.

**Fehlt `DESIGN.md`, brich ab.** Baue nicht improvisiert weiter und triff keine eigenen Designentscheidungen
— ohne Tokens gibt es nichts, woran sich "kein Hex-Wert außerhalb von `tokens.css`" später prüfen ließe.
Melde dem Nutzer knapp, was fehlt, und schlage vor, zuerst `f-design` laufen zu lassen.

Fehlt nur `AGENTS.md`, arbeite mit den Barrierefreiheits-Grundwerten aus `DESIGN.md` Abschnitt 8 weiter
und melde die fehlende Datei im Kurzbericht — das ist kein Abbruchgrund, aber ein Datenverlust.

---

### Schritt 1 — Seitenumfang bestimmen

Kundenvorgabe hat Vorrang, falls im Gespräch eine steht. Ohne Vorgabe: leite One-Pager oder Multipage aus
der Nische ab und gib die Begründung in **einer Zeile** aus, damit der Nutzer sie überstimmen kann, bevor
gebaut wird — z. B. `Seitenumfang: One-Pager (Nische Handwerk, 4 Pflichtelemente passen auf eine Seite ohne
Stauung)`.

Die Sektionen kommen aus den Nischen-Pflichtelementen, die `f-design` im Abschnitt "Herkunft" von
`DESIGN.md` bzw. im Abschnitt "Nischen-Pflicht" von `AGENTS.md` dokumentiert. Prüfe beide Stellen — je nach
Durchlauf steht die Liste mal nur in `AGENTS.md`, mal in beiden. Fehlt sie in beiden Dateien vollständig,
leite die Pflichtelemente hilfsweise aus der Branche in `DATEN.md` ab und sag das im Kurzbericht offen dazu.

Faustregel: bis vier Pflichtelemente plus Kontakt → One-Pager mit Ankernavigation. Fünf oder mehr, oder ein
Bestell-/Buchungsflow mit eigenem Zustand (Warenkorb, Formular-Mehrschritt) → eigene Unterseite dafür,
Rest bleibt One-Pager.

---

### Schritt 2 — Ordnerstruktur & Tokens anlegen

Lege die Ausgabestruktur an:

```
index.html, leistungen.html, …
assets/tokens.css        alle Werte aus DESIGN.md
assets/style.css
assets/app.js            Burger, Warenkorb-UI, Karten-Consent
assets/platzhalter.js    wird von complete entfernt
platzhalter.html
PLATZHALTER.md
img-src/BILDER.md
```

Übersetze **jeden** Wert aus `DESIGN.md` (Farben, Typografie-Größen, Zeilenhöhen, Radien, Schatten,
Spacing-Skala) 1:1 in CSS Custom Properties in `assets/tokens.css`. Keine abweichenden Werte erfinden, keine
Zwischenwerte interpolieren — steht in `DESIGN.md` kein Token für einen Fall, ergänze es nicht selbst,
sondern nimm den nächstliegenden vorhandenen Token und vermerke die Lücke im Kurzbericht.

---

### Schritt 3 — Statische Website bauen

HTML, CSS, JS ohne Build-Schritt — direkt per Doppelklick auf `index.html` im Browser öffenbar. Kein Node,
kein Framework (auch kein CDN-Tailwind), keine UI-Bibliothek. Der Grund: diese Seiten werden oft auf einem
fremden Rechner im Akquise-Gespräch gezeigt, ohne `npm install` und ohne Internetverbindung für ein CDN.

- Semantisches HTML: `header/nav/main/section/footer`, eine `h1` pro Seite, saubere Heading-Hierarchie.
- `<!doctype html>`, `<html lang="de">`, Viewport-Meta, sinnvoller `<title>` + Meta-Description.
- Mobile-first, responsiv nach den Breakpoints aus `DESIGN.md`, kein horizontales Scrollen.
- **Burger-Menü:** auf Mobil (laut Breakpoint aus `DESIGN.md`) immer aktiv, unabhängig von der Anzahl der
  Navigationspunkte. Ab fünf oder mehr Navigationspunkten wird das Burger-Menü zusätzlich auch auf Desktop
  verwendet — eine fünfte Ebene in der horizontalen Nav wirkt gedrängt, unabhängig vom Designsystem.
- Icons als Inline-SVG, keine Emojis als UI-Element.

---

### Schritt 4 — Google Maps einbinden

Standort aus `DATEN.md`. **Zwingend Google Maps**, ausdrücklich keine andere Karten-API — das ist eine
feste Vorgabe der Pipeline, kein Vorschlag zum Abwägen.

**Zwei-Klick-Consent, kein direktes iframe.** Ein direkt eingebettetes Google-Maps-iframe lädt beim
Seitenaufruf Drittanbieter-Inhalte und setzt Cookies, bevor der Besucher zugestimmt hat — in Deutschland ein
DSGVO-Problem. Baue stattdessen eine statische Vorschaufläche (Token-Farbe, Kartenausschnitt-Icon, Adresse
als Text, Knopf "Karte laden"). Erst der Klick auf den Knopf setzt das iframe in den DOM:

```html
<div class="map-consent" data-address="Musterstraße 1, 12345 Musterstadt">
  <p>Adresse: Musterstraße 1, 12345 Musterstadt</p>
  <button type="button" data-action="load-map">Karte laden</button>
</div>
```

```js
// assets/app.js
document.querySelectorAll('[data-action="load-map"]').forEach(btn => {
  btn.addEventListener('click', () => {
    const wrap = btn.closest('.map-consent');
    const address = encodeURIComponent(wrap.dataset.address);
    wrap.innerHTML = `<iframe title="Karte" loading="lazy"
      src="https://www.google.com/maps?q=${address}&output=embed"></iframe>`;
  });
});
```

Der keyless `output=embed`-Modus braucht keinen API-Key — passt zur "kein Node, kein Framework"-Regel aus
Schritt 3, ohne dass der Kunde später eine Google-Cloud-Abrechnung einrichten muss.

**Fehlt die Adresse in `DATEN.md`**, wird die gesamte Kartensektion zu einem Klasse-A-Platzhalter (siehe
Schritt 6) statt zu einer Karte ohne Ziel — eine Karte ohne Adresse ist kein Darstellungsproblem, sondern
ein Datenproblem.

---

### Schritt 5 — Bestell- und Buchungs-UI

Baue Warenkorb, Mengenauswahl und Formularfelder mit allen Zuständen: leer, gefüllt, Fehler, Absenden,
Bestätigung. Klickbar und im Akquise-Gespräch vorführbar — **aber ohne Logik dahinter**. Ein Klick auf
"Bestellen" darf sichtbar reagieren (Zustand wechselt, Warenkorb-Zähler steigt), aber nichts versenden,
nichts speichern, nichts an ein Backend schicken. Die Verdrahtung (E-Mail, WhatsApp, Zahlungsanbieter)
ist Aufgabe von `complete` und wird dort als Klasse-D-Platzhalter aufgelöst (siehe Schritt 6) — hier wird
nur das Ziel des Formulars als Lücke markiert, nicht die UI selbst.

---

### Schritt 6 — Platzhalter setzen und klassifizieren

Jede Lücke bekommt eine von fünf Klassen, weil `complete` jede anders behandeln muss:

| Klasse | Inhalt | Regel für `complete` |
|---|---|---|
| A — hart | Preise, Öffnungszeiten, Allergene, Kontakt, Adresse, Impressum, Zertifikate, Bewertungen, Personennamen | nie erfinden, Sektion neutral umbauen oder entfernen |
| B — weich | Fließtexte, Überschriften, Alt-Texte, Meta-Beschreibungen, Labels | frei schreiben |
| C — Bild | Hero, Galerie, Team, Produkte | lizenzfrei ersetzen oder auf Token-Farbfläche ausweichen |
| D — Funktion | Ziel des Bestell- oder Buchungsformulars | Logik anbinden (E-Mail, WhatsApp, Backend) |
| E — Bewegtbild | Drohnenflug, Imagevideo | nie erfinden, nur eine Stufe zurückfallen |

**Format:** `{{PH-A-012:PREIS_MARGHERITA}}` — Klasse, laufende Nummer, sprechender Name. Jedes
Platzhalter-Element trägt zusätzlich `data-ph-id="PH-A-012"` und `data-ph-class="A"` als HTML-Attribute —
das ist der Haken, an dem Schritt 7 (Sichtbarmachen) und die Register-Prüfung in Schritt 9 greifen.

Bei Medien wird die ID zum Dateinamen, damit der Kunde die Datei nur passend benannt ablegen muss:
`img-src/PH-C-003_hero.jpg`. Referenziere den späteren Dateinamen bereits jetzt im `src`-Attribut mit einem
`onerror`-Fallback auf die Token-Farbfläche — legt der Kunde die richtig benannte Datei ab, erscheint das
Bild ohne dass irgendjemand nochmal Code anfassen muss:

```html
<img src="img-src/PH-C-003_hero.jpg" alt="{{PH-B-004:ALT_HERO}}"
     data-ph-id="PH-C-003" data-ph-class="C"
     onerror="this.classList.add('ph-fallback')" />
```

**Startseiten-Medien als dreistufige Leiter.** Der Hero muss in jeder Datenlage funktionieren, unabhängig
davon, wie viel der Kunde am Ende liefert:

1. Drohnenvideo `PH-E-001` — Rundflug über den Betrieb, stumm, in Schleife, mit Standbild als Poster
2. Standbild `PH-C-001` — Drohnenfoto oder bestes Außenfoto
3. Token-Farbfläche mit Betriebsname — greift immer, bricht nie

Team-Sektion analog: `PH-C-010` bis `PH-C-015` für das Mitarbeiter-Shooting, mit Fallback auf eine
textbasierte Team-Liste ohne Fotos. Jede Stufe muss ohne Layoutsprung greifen — teste das gedanklich durch,
indem du dir vorstellst, nur Stufe 3 wäre je verfügbar.

---

### Schritt 7 — Platzhalter sichtbar machen

Zwei Wege, beide werden gebaut:

**Fixierter Balken.** Unten auf jeder Seite ein schmaler Balken mit dem Knopf "Platzhalter ansehen". Ein
Klick schaltet eine Body-Klasse um, die alle `[data-ph-id]`-Elemente farbig umrandet und ein Badge mit ID
und Klasse einblendet; nochmal klicken schaltet zurück. Liegt in `assets/platzhalter.js` und **wird von
`complete` restlos entfernt** — dieses Skript darf nie beim Kunden landen, es ist reines Übergabe-Werkzeug.

**`platzhalter.html`.** Eine Übersichtsseite: alle Platzhalter nach Klasse gruppiert, jeder mit Sprunglink
zur Fundstelle (Anker-Link ins jeweilige HTML-Dokument). Das ist die Seite, die im Akquise-Gespräch oder per
Mail an den Kunden geht, damit er weiß, was er liefern muss — ohne dass er den Code lesen muss.

---

### Schritt 8 — Register schreiben

**`PLATZHALTER.md`** mit den Spalten:

```
| ID | Klasse | Datei:Zeile | Was fehlt | Beispiel | Wenn leer bleibt |
```

Die letzte Spalte ist die Anweisung an `complete` — dadurch kommt `complete` ohne Rückfrage aus. Formuliere
sie konkret genug, dass ein zweiter Agent ohne weiteren Kontext danach handeln kann, z. B. "Sektion
entfernen, Nav-Anker mitentfernen" statt nur "weglassen".

**`img-src/BILDER.md`** mit den Spalten:

```
| ID | Zweck | Seitenverhältnis | Mindestbreite | Motiv | Alt-Text | Rechtehinweis |
```

Rechtehinweis heißt konkret, nicht pauschal "Rechte klären": Drohnenaufnahmen brauchen in Deutschland einen
EU-Drohnenführerschein und je nach Gebiet eine Genehmigung, Mitarbeiterfotos brauchen eine schriftliche
Einwilligung jedes Abgebildeten. Trag das wörtlich in die Zeile, nicht nur einmal als Fußnote — der Kunde
liest oft nur die eine Zeile zu seinem Bild.

---

### Schritt 9 — Qualitätstor

Prüfe hart. Bei jedem Verstoß nachbessern und erneut prüfen — **nicht** ausliefern und den Verstoß nur
erwähnen.

- Kein Hex-, Pixel- oder Schriftgrößenwert außerhalb von `tokens.css`.
- Jede `PH-`-ID kommt **genau einmal** im Code (als `data-ph-id`) und **genau einmal** im Register vor —
  prüfe beide Richtungen per `grep`, keine Waise in eine der beiden Richtungen.
- Kein Lorem Ipsum, kein "Muster GmbH", kein Beispielpreis — jede Zahl und jeder Name ist entweder aus
  `DATEN.md` belegt oder ein Klasse-A-Platzhalter.
- Der Hero funktioniert auf allen drei Medienstufen ohne Layoutsprung (gedanklich einzeln durchtesten).
- Nischen-Pflichtelemente sind in maximal einem Klick erreichbar.
- Kontrastwerte, sichtbarer Fokus, Touch-Ziele entsprechen `AGENTS.md`; rechne Kontraste nach, schätze
  sie nicht.
- Öffnet fehlerfrei, keine Konsolenfehler, kein horizontales Scrollen auf 375px Breite.
- `assets/platzhalter.js` ist nur über den fixierten Balken erreichbar, nicht versehentlich Teil der
  eigentlichen Kundeninhalte (z. B. nicht im Footer-Text erwähnt).

---

### Schritt 10 — Übergabe

Kurzbericht an den Nutzer: Anzahl Platzhalter je Klasse, was der Kunde liefern muss (in einem Satz pro
fehlender Kategorie, nicht als Datei-Dump), und jede Lücke aus Schritt 0/1, die mit einer Annahme statt
einer Vorgabe geschlossen wurde.

## Qualitätstor — Kurzfassung

Die vollständige Prüfliste steht in Schritt 9. Vor der Übergabe müssen alle Punkte dort grün sein, sonst
zurück zum jeweiligen Schritt — nicht mit einer Anmerkung ausliefern.

## Fallstricke

**Nicht die Tailwind-Gewohnheit aus verwandten Skills übernehmen.** Wer schon einmal statische Seiten mit
Utility-CSS gebaut hat, tippt schnell `<script src="cdn.tailwindcss.com">`. Genau das ist hier verboten —
die Seiten müssen offline und ohne Internetzugriff funktionieren.

**Nicht die Karte direkt einbetten, weil es schneller geht.** Ein iframe ohne Consent-Klick ist kein
Implementierungsdetail, sondern ein Rechtsproblem, sobald die Seite live geht. Der Zwei-Klick-Umweg ist
keine Vorsichtsmaßnahme zum Abwägen, sondern die Vorgabe.

**Nicht Klasse B mit Klasse A verwechseln.** Eine erfundene Überschrift ("Ihr Meisterbetrieb seit Jahren")
ist erlaubt, weil sie austauschbarer Fließtext ist. Eine erfundene Jahreszahl im selben Satz ist es nicht.
Trenne im Zweifel den Satz, statt die ganze Zeile als eine Klasse zu behandeln.

**Nicht das Register nachträglich vergessen zu aktualisieren.** Wer beim Bauen einen Platzhalter umbenennt
oder verschiebt, muss `PLATZHALTER.md`/`BILDER.md` im selben Arbeitsschritt mitziehen — sonst bricht die
Grep-Prüfbarkeit aus Schritt 9 leise, ohne dass es beim Bauen auffällt.

**Nicht bei fehlendem `AGENTS.md` raten, welche Kontrastwerte gelten.** `DESIGN.md` allein deckt nicht
immer alle Barrierefreiheits-Details ab. Fehlt `AGENTS.md`, im Kurzbericht ehrlich sagen, dass diese Prüfung
unvollständig war — nicht so tun, als wäre sie durchgelaufen.

**Nicht die drei Medienstufen nur für den Hero mitdenken.** Dieselbe Fallback-Logik gilt für die
Team-Sektion und jede weitere Bildgruppe mit mehreren Motiven — wer sie nur beim Hero baut, bekommt beim
nächsten Kunden mit leerer Team-Galerie einen Layoutbruch.
