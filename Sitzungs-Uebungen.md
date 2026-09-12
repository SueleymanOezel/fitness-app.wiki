# Übungen während des Trainings ändern/einfügen

**Gemerged, deployed, live verifiziert — PR #65, Stand 11.09.2026.**

Nutzer-Wunsch, unabhängig von der Wettbewerbsanalyse-Priorisierung eingeschoben (siehe [Aktive-Satz-Anzeige](Aktive-Satz-Anzeige)). Architektonisches Vorhaben (voller `superpowers:brainstorming`-Pfad). Spec: `docs/superpowers/specs/2026-09-11-sitzungs-uebungen-design.md`, Plan: `docs/superpowers/plans/2026-09-11-sitzungs-uebungen-plan.md`. Kern-Entscheidung im Brainstorming: Änderungen während einer Sitzung gelten **nur für diese eine Trainingseinheit**, nicht dauerhaft im Plan (die aufwendigere der beiden Optionen, aber vom Nutzer bewusst gewählt).

**Umgesetzt per Subagent-Driven Development** in Worktree/Branch `worktree-sitzungs-uebungen`, vier Tasks: neue Tabelle `workout_session_exercises` (Migration `0011`) als einmalige Momentaufnahme der Tages-Übungen beim Sitzungsstart (nicht beim Fortsetzen einer offenen Sitzung); `useWorkoutSession` liest die Übungsliste seitdem aus dieser Tabelle statt live aus dem Plan-Tag; `ExercisePicker` aus dem Plan-Editor in eine geteilte Komponente extrahiert; „Übung hinzufügen"/„Entfernen" auf der Trainings-Session-Seite — Entfernen nur möglich, solange für die Übung noch kein Satz erfasst wurde.

**Task 2 hatte eine dokumentierte, geprüfte Abweichung vom Plan-Text:** der Plan-Text hätte einen bestehenden Test gebrochen — der Implementer ergänzte eine Absicherung, die beide Folgeabfragen überspringt, wenn keine Sitzung existiert; vom Task-Reviewer unabhängig als korrekte Lücken-Korrektur bestätigt.

**Finale Whole-Branch-Review (Opus) fand zwei Important-Funde**, in einer gebündelten Fix-Welle behoben: (1) der „Entfernen"-Button blendete sich nur bei Arbeitssätzen aus, nicht bei reinen Aufwärmsätzen — widersprach der eigenen Plan-Vorgabe und hätte Sätze unerreichbar zurückgelassen; (2) keine Rückwirkung für eine bereits offene Sitzung zum Zeitpunkt des Migrations-Deployments — Backfill-INSERT für alle zu diesem Zeitpunkt noch nicht abgeschlossenen Sitzungen an Migration `0011` angehängt. Scoped Re-Review bestätigte beide plus zwei zugehörige Test-Ergänzungen ADDRESSED. Drei Minor-Funde bewusst zurückgestellt (Übungskatalog lädt auf der Sitzungsseite immer vollständig; identische Accessible-Names bei mehreren „Entfernen"-Buttons — bestehendes Muster; zwei benachbarte Primär-Buttons).

**Stand: 942/942 Tests grün**, Lint sauber, `tsc -b --noEmit` sauber, `npm run build` erfolgreich.

**Live-Verifikation im echten Chrome-Tab gegen Produktion:** Wegwerf-Testplan/-Tag angelegt, Training gestartet — die geplante Übung war korrekt per Momentaufnahme übernommen; „Kniebeuge" mittig hinzugefügt (erscheint sofort mit eigenem Entfernen-Button) und wieder entfernt; danach denselben Plan-Tag im Editor geöffnet — zeigte weiterhin nur die ursprünglich geplante Übung, „Kniebeuge" ist dort nie aufgetaucht (Kernversprechen live bestätigt). Zusätzlich gezielt den Fix aus der finalen Review geprüft: ausschließlich einen Aufwärmsatz erfasst — „Entfernen"-Button verschwand korrekt trotz fehlendem Arbeitssatz. Testplan danach gelöscht, Produktionsdaten unverändert. Konsole ohne Fehler.

Nächstes priorisiertes Wettbewerbsanalyse-Vorhaben: [Motivations-Layer](Motivations-Layer).
