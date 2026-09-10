# Home-Dashboard (P0/1)

**Gemerged, deployed, live verifiziert — PR #48, Merge-Commit `086ad96`, Stand 08.09.2026.**

**Ziel:** `HomePage.tsx` bekommt echten Inhalt statt des Produktions-Platzhalters „Platzhalter – Inhalt folgt in Phase 2/3." — eine feste Statusübersicht (Kalorien heute, aktiver Trainingstag, Gewichtsänderung) plus drei neue, optionale Graphen (H1 Aktivitätsraster, H2 Wochen-Kurzform, H3 Trends), gebaut mit denselben [Phase-6](Phase-6-Design-Spec)-Design-Bausteinen wie Training/Ernährung/Körper. Spec: `docs/superpowers/specs/2026-09-06-home-dashboard-design.md`, Plan: `docs/superpowers/plans/2026-09-06-home-dashboard-plan.md` (bereits am 06.09.2026 geschrieben und freigegeben, bewusst zurückgestellt bis nach der Phase-6-Nachschärfung — jetzt als erster P0-Fix aus dem [Critique-Re-Run](Home) umgesetzt, unverändert wie ursprünglich geplant, gefolgt von [Login-Redesign](Login-Redesign)).

**Keine neue Migration.** `day_status`/`health_sync_data` bleiben ungenutzte Tabellen — Trainingstag/Restday wird live aus `workout_sessions.beendet_am` abgeleitet, nicht aus einer vorab gepflegten Kalendertabelle.

**8 Tasks, umgesetzt per `superpowers:subagent-driven-development` in isoliertem Worktree/Branch `worktree-home-dashboard`:**
- Task 1 (`home-charts.ts`/`use-home-analysis.ts`, Grundfunktionen): Commit `405aa54`, Review clean.
- Task 2 (H1 Aktivitätsraster): Commit `856f3d2`, Review clean — der Implementer fand einen echten Fehler im Plan-Text selbst und korrigierte ihn eigenständig, vom Reviewer als richtige Entscheidung bestätigt.
- Task 3 (H2 Wochen-Kurzform): Commit `0da203f`, Review clean.
- Task 4 (H3 Trends/Sparklines): Commit `6029a33`, Review clean — einziger Home-Graph mit Recharts, Farben literal aus `chart-colors.ts` (Gewicht Blau `#4f6ca5`, Kalorien Mint `#6efde6`).
- Task 5 (`HomeChartList`): Commit `e26ad08`, Review clean.
- Task 6 (`HomePage.tsx`, Statuskarten + Dashboard — der eigentliche P0-Fix): Commits `ddc50de`→`4af8c0b`, **1 Fix-Runde** (Review auf Opus, extra Sorgfalt weil App-Startseite). Verdict „Needs fixes" — kein Critical, 4 Important: (1) drei Karten stapelten sich ohne Abstand — dieselbe Fehlerklasse wie der bereits einmal gefundene [Plan-2d](Phase-6-Plan-2d-Analyse-Seiten)-Bug; (2) die „kein Häkchen → keine Abfrage"-Testassertion war tautologisch (React.lazy+Suspense macht den Chart-Titel synchron unsichtbar, unabhängig vom Gating); (3) ein aktiver Plan ohne Tage rendert eine leere Trainingskarte (Leerzustand fehlte); (4) ein Nutzer mit genau einer Gewichtsmessung bekam „Keine Messwerte." statt des tatsächlichen Werts. Alle vier behoben (Commit `4af8c0b`), Scoped Re-Review bestätigte alle vier ADDRESSED, 791/791 Tests grün.
- Task 7 (`HomeAnalysisPage` + Route `/home/analyse`): Commit `915c56a`, Review clean.
- Task 8 (Abschluss): volle Suite/Lint/Typecheck/Build lokal grün, `docs/domaenenmodell.md` um einen „Home-Bereich"-Absatz ergänzt.

**Stand nach Task 8: 793/793 Tests grün** (114 Dateien), Lint ohne Fehler und Warnungen, `tsc -b --noEmit` sauber, `npm run build` erfolgreich. Neue lazy Chunks: `HomeAnalysisPage`, `ActivityGridChart`, `WeeklySummaryList`, `HomeSparklines`, dazu ein `home-charts`-Sammel-Chunk — durchgängig winzig, wie bei jedem anderen Graphen seit Phase 5. Keine Migration.

**Manuelle Browser-Verifikation** (Fixture-Ansatz über eine Wegwerf-Testseite, nicht committet): die drei Statuskarten stapeln sich mit sichtbarem Abstand; Training-Karte zeigt „Push/Pull/Legs — Push"; Gewicht-Karte zeigt „82,5 kg (−0,5 kg seit dem letzten Eintrag)"; H1 (Aktivitätsraster) zeigt 91 Zellen, davon 2 korrekt als Trainingstag erkannt; H2 (Wochen-Kurzform) zeigt „2026-KW34 0 Trainingseinheiten · −0,5 kg" und „2026-KW35 2 Trainingseinheiten · Ø 300 kcal"; H3 (Trends) zeichnet Gewicht in Blau, Kalorien in Mint. Konsole ohne Fehler.

**Whole-Branch-Review (Opus) und eine Fix-Welle abgeschlossen:** Verdict „Ready to merge? With fixes" — kein Critical, 2 Important, mehrere Minor. (1) die Kalorien-Karte (`DailySummary`) verlinkte — anders als Training und Gewicht — in keinen Bereich, obwohl die Spec ausdrücklich verlangt, dass alle drei Karten in ihren Bereich verlinken; (2) H1s Grid-Zellen erben `padding: 8px 0` aus der globalen `li`-Übergangsregel in `index.css` — dieselbe index.css-Durchschlag-Fehlerklasse wie schon zweimal zuvor im Projekt. Beide behoben (`<Link to="/nutrition">` ergänzt, `p-0` auf H1s `<li>`). Vier weitere Minor-Funde im selben Rutsch mitgenommen (deutsche Zahlenformatierung, Singular/Plural bei „1 Trainingseinheit", ein widersprüchlicher Testname, fehlende `toHaveClass`-Assertion auf den Statusfarben). Vier weitere Minor-Funde bewusst für Phase 7 (Härtung) geparkt.

Scoped Re-Review bestätigte alle sechs Findings ADDRESSED, keine neue Breakage. 794/794 Tests grün.

**Zusätzlich unabhängig von Codex (GPT-5.6-Sol) gegengeprüft** — fand einen eigenständigen P2-Fund, den auch das Opus-Review nicht hatte: H1s Aktivitätsraster hält die Wochentag-Spalten nicht kalendarisch ein (`grid-cols-7` reiht nur in Dokumentreihenfolge, keine Wochentag-Offset-Logik). **Bewusst nicht behoben:** eine Spec-vs-Plan-Inkonsistenz, die vor dieser Session entstand — rein kosmetisch, ein korrekter Fix bräuchte eine eigene Design-Entscheidung. Für eine künftige Politur-Runde vorgemerkt.

**PR #48 gegen `master` gemergt** (Merge-Commit `086ad96`, alle vier CI-Checks grün), Worktree und Branch entfernt. **Live deployed**, Hash-Sanity-Check bestanden (`index-8zAq7yMV.js`). **Echte Live-Verifikation abgeschlossen** über den echten, eingeloggten Chrome-Tab: `/` zeigt die echte Statusübersicht statt des Platzhalters, alle drei Karten stapeln sich mit Abstand, der „Zum Ernährungsbereich"-Link ist da. Ein transienter Kaltstart-Flake beim allerersten Laden (Gewicht-Karte zeigte kurzzeitig einen Ladefehler trotz `200`-Response) ist nicht reproduzierbar und kein Code-Bug. H1s Zellen sind exakte Quadrate, `/home/analyse` funktioniert mit `ZeitraumSwitch` und Häkchen-Persistenz.

**Damit ist das Home-Dashboard (P0/1 aus dem Critique-Re-Run) vollständig abgeschlossen.**
