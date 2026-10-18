# Audit-Block 3a: Ehrliche Sätze und deutsche Übungsnamen (PR #82)

Gemerged (`8fdffa5`), deployed und live verifiziert. Teil 3a von Block 3 („ehrliche Daten und Logik“) nach dem Mobile-Audit vom 13.10.2026. Block 3 ist in drei Zyklen geteilt: 3a Training (dieses Dokument), 3b Löschen und Körper-Datum, 3c 404, Login-Fehler und `aria-label`.

## Was sich geändert hat

- **Satz-Regel** (`src/lib/set-values.ts`, `parseSetInput`): Wiederholungen sind Pflicht (ganze Zahl, mindestens 1), das Gewicht ist optional (Eigengewicht-Übungen) und mindestens 0, mit Komma oder Punkt. Beim Erfassen wird ein leerer Satz oder einer mit 0 Wiederholungen abgelehnt, die Meldung steht am Feld.
- **Sätze in der Session korrigieren**: Eine Zeile in „Erfasste Sätze“ antippen öffnet den Dialog `SetEditDialog` (Gewicht, Wiederholungen, RIR, Aufwärmsatz). Fehler beim Speichern stehen im Dialog.
- **Aufwärmsätze als Zeilen**: Sie erscheinen in der Tabelle als „Aufw. 1“, „Aufw. 2“ (gedämpft). Die Arbeitssätze zählen weiter 1, 2, 3, und „Satz N von M“ zählt wie bisher nur Arbeitssätze.
- **Historie**: Das Feld „Wiederholungen“ lässt sich nicht mehr leeren oder auf 0 setzen (Meldung, alter Wert kommt zurück). Die Felder parsen mit derselben Zahlen-Regel wie die Session, ein Gewicht mit Komma wird dort nicht mehr still verworfen. Ein alter Satz ohne Wiederholungen löst beim bloßen Antippen und Verlassen keine Meldung aus.
- **Deutsche Übungsnamen**: `exerciseName()` (`src/lib/exercise-name.ts`) liefert den deutschen Namen, sonst den englischen. Die Historie nutzt es, und die Analyse hat eine einzige Quelle (`use-training-analysis.ts`), von der alle Graphen den Namen erben. Eine gelöschte Übung zeigt „Unbekannte Übung“.

## Neue Bausteine

`parseSetInput`, `SetEditDialog`, `RirChips` (geteilte RIR-Chips), `exerciseName`.

## Bewusst nicht dabei

Löschen eines einzelnen Satzes (kommt in 3b mit dem einheitlichen Lösch-Muster), ein Datenbank-Constraint auf `wiederholungen` (alte Zeilen mit `null` blieben sonst ungültig, deshalb keine Migration), Umbau der Historie auf den Dialog.

## Offene kleine Punkte

Schließt man den Dialog während eines laufenden Speicherns und es scheitert, geht der Fehler an ein ausgehängtes Formular. Die Fehlermeldung im Historie-Feld steckt im `<label>` (besser `aria-describedby`). Ein ungültiges Gewicht oder RIR in der Historie kehrt still zum alten Wert zurück.

## Prüfung

Volllauf grün, Lint und Typprüfung sauber, kein GSAP im Entry-Chunk. Sicht-Prüfung bei 390 px mit Fixture-Daten: Aufwärmzeile, Dialog öffnet genau einmal, Meldung im Dialog, genau ein PATCH beim Speichern, leerer Satz wird abgelehnt, Historie mit deutschen Namen. Keine Migration.

## Verweise

- Spec: `docs/superpowers/specs/2026-10-18-ehrliche-saetze-block3a-design.md`
- Plan: `docs/superpowers/plans/2026-10-18-ehrliche-saetze-block3a-plan.md`

## Einordnung

Als Nächstes: Block 3b (einheitliches Lösch-Muster, Körper-Datum-Duplikat, Fehlerzustände in Hooks), danach 3c.
