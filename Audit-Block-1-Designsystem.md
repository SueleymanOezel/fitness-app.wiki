# Audit-Block 1: Einheitliches Designsystem (PR #78)

Gemerged (`d4925fe`), deployed und live verifiziert. Antwort auf den Mobile-Audit vom 13.10.2026, in dem „Konsistenz“ mit 1/4 bewertet war: Zwei Designgenerationen liefen parallel.

## Was sich geändert hat

- **Basis-Layer** (`src/index.css`): Die alten Element-Regeln (Rahmen, kleiner Radius, Außenabstände, zentrierte Listenzeilen, Link-Polster) sind entfernt. Übrig sind Typo-Skala, Layout-Gerüst, 44-px-Tap-Höhen und ein Rhythmus von 24 px zwischen den Sektionen einer Seite (`main > *`). Den Rest setzt Tailwinds Preflight zurück.
- **Typografie**: Zeilenhöhe ohne Einheit (`1.45`); h1 28/36 px, h2 20/22 px, h3 17 px; Überschriften linksbündig, außer Login-Logo und Abschluss-Screen.
- **Flächen-Regel**: Seite `bg`, Karte `surface`, Bedienelement `surface-raised`. Buttons, Chips und Felder sind dadurch auch in Karten sichtbar. Keine Karte in einer Karte.
- **Rezepte** (`src/lib/ui-classes.ts`): `fieldLabelClass`, `checkLabelClass`, `linkClass`, `listClass`, `listRowClass`; `cardClass` mit 12 px Innenrhythmus; Feldtext 16 px, damit iOS beim Antippen nicht zoomt.
- **Alle Bereiche migriert**: Training, Ernährung, Körper, Profil, Login, Dialoge, Analyse, Home.
- **Schutz gegen Rückfall**: ESLint (`no-restricted-syntax`) verlangt Design-Klassen an Feldern, Labels und `Pressable`.

## Nachbesserung (PR #79)

Bei der Dialog-Prüfung in der Handy-Ansicht gefunden und behoben: Die Button-, Feld- und Chip-Rezepte trugen noch `m-0` (nur gegen die alte Basisregel nötig) und hebelten damit den 12-px-Abstand der Karten aus. Dialoge schrumpften auf ihren schmalsten Inhalt; der Inhalt hat jetzt eine feste Breite bis 28rem, das `<dialog>` hebt die Browser-Maximalbreite auf. Die Überschrift im Produkt-Formular steht jetzt in der Karte.

## Verweise

- Spec: `docs/superpowers/specs/2026-10-13-einheitliches-designsystem-block1-design.md`
- Plan: `docs/superpowers/plans/2026-10-13-einheitliches-designsystem-block1-plan.md`

## Einordnung

Teil 1 von 4 der Audit-Fixes. Als Nächstes: Block 2 (Hero-Bereiche je Tab, kompakte Listen, Leerzustände, Home-Dashboard), danach Block 3 (ehrliche Daten und Logik) und Block 4 (Performance, PWA, Security).
