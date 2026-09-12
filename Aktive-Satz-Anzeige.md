# Aktive Satz-Anzeige beim Training

**Gemerged, deployed, live verifiziert — PR #64, Stand 11.09.2026.**

Erstes von sechs Punkten aus einer Wettbewerbsanalyse-Recherche (Feature-Lücken gegenüber einer nicht namentlich genannten Referenz-App, siehe „Wettbewerber-Referenzen" in `CLAUDE.md`), vom Nutzer priorisiert. Bounded-Task (kein Spec/Plan-Dokument, `superpowers:brainstorming` + `superpowers:test-driven-development`). Bewusste Scope-Entscheidung im Brainstorming: **kompakte Liste statt vollständig editierbarer Tabelle** — `WorkoutSessionPage` zeigte vorher gar keine Liste bereits erfasster Sätze, nur einen Zähler-Text.

**Umgesetzt:** neue `LoggedSets`-Komponente in `WorkoutSessionPage.tsx`, zeigt die bereits erfassten Arbeitssätze der geöffneten Übung oberhalb des Eingabeformulars („Satz 1: 60 kg × 10 Wdh." mit Häkchen-Icon — dieselbe Ikonographie, die `ExercisePicker` schon als „ausgewählt"-Häkchen nutzt). Aufwärmsätze nur als Zähler-Zeile („N Aufwärmsätze", korrektes Singular/Plural), keine eigenen Zeilen.

**Code-Review fand keine Critical/Important-Funde**, zwei Minor-Testlücken (fehlende negative Assertions für „nur Aufwärmsätze"/„nur Arbeitssätze") in derselben Runde nachgezogen.

**Stand: 923/923 Tests grün**, Lint sauber, `tsc -b --noEmit` sauber, `npm run build` erfolgreich. Keine Migration.

**Live-Verifikation im echten Chrome-Tab gegen Produktion:** Wegwerf-Testplan angelegt, aktiviert, Training gestartet, ein Satz (60 kg × 10 Wdh.) erfasst — Liste zeigt korrekt „Satz 1: 60 kg × 10 Wdh.", Formular springt automatisch auf „Satz 2". Testplan danach wieder gelöscht (die zugehörige, nicht abgeschlossene Session bleibt laut Schema als verwaistes `workout_plan_day_id = null`-Datenobjekt bestehen — unsichtbar in der UI, kein neues Problem dieses Tasks). Konsole ohne Fehler.

Restliche Wettbewerbsanalyse-Punkte: siehe [Sitzungs-Uebungen](Sitzungs-Uebungen) (unabhängig eingeschoben) und [Motivations-Layer](Motivations-Layer) (Punkt 5, Motivations-Layer). Muscle Focus/Neglect über die Historie (Punkt 4) ist noch offen.
