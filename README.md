# f-site

Ein [Claude Code](https://claude.com/claude-code) Skill, der aus `DATEN.md`, `DESIGN.md` und `AGENTS.md` eine fertige, statische Kundenwebsite baut — mit sauber klassifizierten, registrierten Platzhaltern statt erfundener Inhalte.

## Rolle in der Pipeline

```
Find-Shop → Research → f-design → f-site → complete
```

`f-site` ist Schritt vier: Er liest das Designsystem aus [`f-design`](https://github.com/JusimWerle/f-design) und die recherchierten Rohdaten und übersetzt beides in echtes HTML/CSS/JS — ohne Build-Schritt, ohne Framework. Alles, was in den Quelldateien fehlt, wird ein registrierter, maschinenlesbarer Platzhalter statt einer Erfindung. Der Nachfolger `complete` füllt diese Lücken später automatisch anhand des Registers.

## Grundprinzip

1. **Nichts erfinden.** Was nicht in `DATEN.md` steht, wird Platzhalter — nicht plausibel gefüllt.
2. **Kein Platzhalter ohne Registereintrag, kein Registereintrag ohne Platzhalter.** Beide Richtungen sind per `grep` prüfbar.
3. **Die Seite muss mit Platzhaltern vorzeigbar sein.** Kein Layoutbruch durch fehlende Bilder, keine toten Klickpfade.

Fünf Platzhalter-Klassen (A–E) steuern, wie ein nachgelagerter Skill jede Lücke behandeln darf — vom hart verifizierten Fakt bis zum frei ersetzbaren Bild.

## Geltungsbereich

Baut die Website — trifft aber keine Designentscheidungen (kommt fertig aus `f-design`/`AGENTS.md`), erfindet keine Inhalte, verdrahtet keine Bestell-/Buchungslogik, beschafft keine Bilder/Videos und deployt nicht.

## Installation

Kopiere `SKILL.md` nach `~/.claude/skills/f-site/SKILL.md` und führe `/reload-skills` aus.

## Lizenz

MIT
