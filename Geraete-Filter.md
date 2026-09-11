# Geräte-Filter

**Gemerged, deployed, live verifiziert — PR #57, Merge-Commit `da739b6`, Stand 10.09.2026.**

Bounded-Task (kein Spec/Plan-Dokument, direkt per `superpowers:brainstorming`-Bounded-Pfad im Chat abgestimmt). Direkt auf `master` umgesetzt (kein Worktree), Branch `geraete-filter`. Erste der beiden Feature-Wünsche des Nutzers (Bilder/Beschreibung, Geräte-Filter, Übersetzung — siehe [Home](Home)).

**Was gemacht wurde:** Geräte-Filter für `/training/exercises`, exakt analog zum bestehenden Muskelgruppen-Filter aus [Phase 6 Nachschärfung Plan 3](Phase-6-Nachschaerfung-Plan-3-Wall-of-Options) — `exercises.equipment` war bereits importiert, aber nirgends im UI angezeigt. Neues Modul `src/lib/equipment-labels.ts` (`Record<string,string>` + `equipmentLabel()`-Helfer mit Fallback), gleiches Muster wie `muscle-group-labels.ts`, für die 12 Quellwerte. Unterschied zur Vorlage: `equipment` ist ein einzelner Wert (`string | null`), kein Array — Filtervergleich per `===` statt `.includes()`. Zweite Chip-Zeile in `ExercisesPage.tsx`, eigene Reset-Chip „Alle Geräte" (bewusst nicht „Alle" wie bei der Muskelgruppen-Zeile — zwei gleichnamige Buttons wären nicht eindeutig ansprechbar/testbar). Beide Filter kombinieren sich per AND mit der Namenssuche.

**TDD durchlaufen** (RED bestätigt vor jeder Implementierung): `equipment-labels.test.ts` (12 Werte + Fallback), vier neue Fälle in `ExercisesPage.test.tsx` (Filtern, Reset, Kombination mit Muskelgruppen-Filter, Ausblenden der Zeile ohne Geräte-Werte). **Stand: 808 Tests gesamt** (+6 gegenüber der P2-Baseline von 802), davon 3 vorbestehende, unter Volllast flockige `NutritionPage.test.tsx`-Fälle (isoliert grün, nicht von dieser Änderung betroffen). Lint sauber, `tsc -b --noEmit` sauber, Build erfolgreich. Keine Migration nötig (`Domain-Model.md` unverändert, letzte Migration bleibt `0007`).

**Eigener Whole-Diff-Review** (keine Funde) **plus unabhängige Codex-Gegenprüfung** (`gpt-5.6-sol`, inkl. eigener Auszählung der Equipment-Werte aus `scripts/free-exercise-db.json`) — „No actionable defects were identified."

**PR #57 gegen `master` gemergt** (Merge-Commit `da739b6`, vom Nutzer selbst gemergt). **Deployed** (`npm ci && npm run build && firebase deploy --only hosting:vitaloop` im Hauptcheckout — erstmals von Claude selbst ausgeführt). **Live-Verifikation im echten Chrome-Tab gegen Produktion:** `/training/exercises` zeigt alle 12 übersetzten Geräte-Chips alphabetisch sortiert unter der Muskelgruppen-Zeile; Klick auf „Langhantel" filtert korrekt auf Barbell-Übungen, Chip wird aktiv hervorgehoben.
