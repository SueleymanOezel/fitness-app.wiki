# Redesign Phase 2c — Übungskatalog und Übungsauswahl

**Gemerged und deployed — PR #76, Merge-Commit `acfeee6`, Stand 13.10.2026.**

Dritter Teil von Phase 2 des [Redesigns](Redesign-Fundament), nach [Phase 2a](Redesign-Phase-2a) und [Phase 2b](Redesign-Phase-2b). Spec: `docs/superpowers/specs/2026-10-13-uebungskatalog-2c-design.md`, Plan: `docs/superpowers/plans/2026-10-13-uebungskatalog-2c-plan.md`.

**Nutzer-Entscheidung:** Die Filter klappen inline auf, es gibt kein Bottom-Sheet. Die Übungsauswahl ist selbst schon ein Dialog, ein Dialog im Dialog wird so vermieden.

**Gebaut:**
- **`ExerciseFilterChips` einklappbar.** Unter dem Breakpoint `md` (768 px) liegen die Chip-Reihen für Muskelgruppe und Gerät hinter einem Knopf „Filter (N)“ mit `aria-expanded`/`aria-controls`. Für jeden aktiven Filter steht ein Entfernen-Chip da, z. B. „Brust ×“ (zugänglicher Name „Filter Brust entfernen“, ohne `aria-pressed`). Er bleibt auch bei zugeklapptem Panel sichtbar. Ab `md` ist das Panel immer offen und der Knopf weg. Das ist rein mit CSS-Klassen gelöst, nicht mit dem HTML-Attribut `hidden`, weil Tailwind 4 dieses per `display: none !important` erzwingt. Die Props sind unverändert, Katalog und Übungsauswahl bekommen das Verhalten automatisch.
- **Katalog `/training/exercises`.** Die Suche mit Lupe steht oben, das Label „Suche“ ist nur für Screenreader sichtbar. Jede Übung hat eine Unterzeile Gerät · erste Muskelgruppe über die gemeinsame Funktion `exerciseCaption()` (`src/lib/exercise-caption.ts`), die auch die Übungsauswahl nutzt. Bei leerem Ergebnis steht „Keine Übungen gefunden.“ da.
- **Gestaffelter Listen-Reveal** in Katalog und Übungsauswahl: die CSS-Klasse `.list-in` mit `revealDelay()`, 30 ms pro Zeile, gedeckelt auf 12 Zeilen. Unter Reduced Motion ist die Animation aus. Es wird kein GSAP verwendet.

**Verifikation:** `npx vitest run` mit 146 Dateien / 1060 Tests grün, Lint und Typcheck sauber. Jeder Task wurde einzeln reviewt, dazu ein Review über den ganzen Branch mit einer Fix-Welle. Nach dem Deploy stimmt der Live-Hash `index-DnJdhjef.js` mit dem lokalen Build überein, das Bundle enthält „Filter (“ und `.list-in`, und im Start-Chunk ist kein GSAP.

**Gelernt beim Deploy:** Der erste Deploy lief aus einem nicht gepullten Haupt-Checkout. Der Hash-Vergleich passte trotzdem, live war aber der alte Code. Seitdem gilt: Nach dem Merge zuerst `git pull`, und nach dem Deploy zusätzlich einen Text oder eine Klasse aus dem PR im Bundle suchen, nicht nur den Hash vergleichen.
