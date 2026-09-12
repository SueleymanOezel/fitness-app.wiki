# Motivations-Layer — PR-Tracking, Streak, Abschluss-Screen

**Gemerged, deployed, live verifiziert — PR #66, Merge-Commit `57d7b71`, Stand 12.09.2026.**

Erstes der beiden aus der Wettbewerbsanalyse-Priorisierung verbliebenen Vorhaben (Punkt 5 „Motivations-Layer", siehe [Aktive-Satz-Anzeige](Aktive-Satz-Anzeige) für die Liste). Architektonisches Vorhaben (voller `superpowers:brainstorming`-Pfad). Spec: `docs/superpowers/specs/2026-09-12-motivations-layer-design.md`, Plan: `docs/superpowers/plans/2026-09-12-motivations-layer-plan.md`.

**Nutzer-Entscheidungen im Brainstorming:** alle drei Teile (PR-Tracking, Streak, Abschluss-Screen) als **ein** Vorhaben, Abschluss-Screen als Container; Streak zählt **Kalendertage**, nicht Wochen (bewusst gegen die Empfehlung, trotz des Zielkonflikts mit Ruhetagen); PRs werden **nur** am Ende gesammelt gezeigt, kein Live-Hinweis mitten im Satz.

**Kein neues DB-Schema** — Streak und PRs werden vollständig aus vorhandenen Spalten berechnet (`workout_sessions.beendet_am`, `workout_session_sets.gewicht`/`wiederholungen`/`ist_aufwaermsatz`).

**Umgesetzt per Subagent-Driven Development** in Worktree/Branch `worktree-motivations-layer`, fünf Tasks, alle einzeln reviewt (clean beim ersten Versuch):
1. Reine Funktionen `neuePersoenlicheRekorde` (`training-charts.ts`, nutzt das bestehende `epley1RM`) und `aktuellerStreak`/`streakText` (neues `src/lib/streak.ts`, übernimmt die „Trainingstag"-Definition aus `home-charts.ts`s `aktivitaetsraster`).
2. `useTrainingStreak`-Hook (`src/hooks/use-training-streak.ts`, ungebunden an einen Zeitraum).
3. `use-workout-session.ts`: `completeSession` gibt jetzt `{ beendetAm, gesamtKalorien }` zurück statt `void`, neue Funktion `ermittleNeueRekorde` (Historienabfrage gegen `workout_session_sets`, RLS über `workout_sessions.user_id = auth.uid()` schließt die Ownership-Prüfung).
4. `WorkoutSessionPage.tsx`: `complete()` navigiert nicht mehr sofort nach `completeSession()`, sondern zeigt einen neuen `SessionCompletionScreen`-Zustand in derselben Komponente (kein neuer Screen/keine neue Route).
5. Vierte Statuskarte „Streak" auf dem Home-Dashboard, gleiches Muster wie die drei bestehenden.

**Finale Whole-Branch-Review (Opus) fand zwei Important-Funde, die keinem der fünf Task-Reviews aufgefallen waren** — beide in einer gebündelten Fix-Welle behoben (Commit `82aa30e`), Scoped Re-Review bestätigte beide ADDRESSED ohne neue Regression:
1. **Spec-Fehler, kein Implementer-Fehler:** `ermittleNeueRekorde`s Historienabfrage war als einzige mehrzeilige History-Query im ganzen Projekt unpaginiert und unsortiert — PostgREST deckelt sowas still bei `db-max-rows` (1000), was für einen langjährigen Nutzer nach ca. einem halben Jahr Training falsche „neuer Rekord"/„erste Ausführung"-Ergebnisse erzeugt hätte. Jetzt mit `seitenweiseLaden` + `.order('id', ...)` paginiert, wie `use-training-analysis.ts`.
2. **Echtes Render-Rennen, für die gemockten Tests unsichtbar:** zwischen `completeSession()`s internem `reload()` (setzt `session.beendet_am` sofort) und `ermittleNeueRekorde()`s Auflösung konnte der bereits bestehende „bereits abgeschlossen"-Hinweis kurz über dem Abschluss-Screen aufblitzen. Behoben mit einem neuen `abschlussLaeuft`-Flag, das vor jedem `await` in `complete()` gesetzt wird und in der Render-Guard-Reihenfolge vor die alten Guards rutscht. Ein echter Regressionstest (RED-vorher/GREEN-nachher, nicht nur ein Tautologie-Test) beweist, dass die Guard-Reihenfolge greift.

Zehn Minor-Funde aus den Task- und der Whole-Branch-Review wurden triagiert und bewusst zurückgestellt (u. a. Duplikat-Rundungslogik zwischen `use-workout-session.ts` und `training-charts.ts`s privatem `runde`, dieselbe Duplikation bei `zahl()` gegenüber `PersonalRecordsList.tsx`, fehlende Tests für Randfälle) — keiner blockierend, keiner mit Verstärkungseffekt zwischen den fünf Tasks.

**Stand: 974/974 Tests grün**, Lint sauber, `tsc -b --noEmit` sauber, `npm run build` erfolgreich. **PR #66 gemergt**, **deployed** (Hash-Sanity-Check bestanden: `index-C24D21pm.js` lokal = live).

**Live-Verifikation im echten, eingeloggten Chrome-Tab gegen Produktion:** Das Profil des Test-Accounts hatte kein Gewicht hinterlegt — mit Nutzer-Bestätigung testweise 80 kg dauerhaft eingetragen (kein throwaway-Wert). Wegwerf-Plan mit „Kubanische Presse" (nie zuvor trainiert) angelegt, Training gestartet, Satz 30 kg × 8 Wdh. erfasst, abgeschlossen — Abschluss-Screen zeigt „2 Minuten · 13 kcal", „Cuban Press — neues 1RM 38,0 kg (erste Ausführung)" (Epley: 30×(1+8/30)=38,0) und „Erster Trainingstag." Home-Dashboard zeigt dieselbe neue Streak-Karte mit identischem Text. Zweites Training direkt danach mit 40 kg × 8 Wdh. auf derselben Übung zeigt korrekt „neues 1RM 50,7 kg (vorher: 38,0 kg)" statt „erste Ausführung" — der Vergleich gegen die echte Historie funktioniert. Streak blieb bei „Erster Trainingstag." (beide Sessions am selben Kalendertag, wie von der Kalendertag-Definition erwartet). Konsole ohne Fehler. Beide Wegwerf-Sessions und der Wegwerf-Plan danach wieder gelöscht.

**Nächster Schritt:** aus der Wettbewerbsanalyse-Liste ist jetzt nur noch Punkt 4 (Muscle Focus/Neglect über die Trainingshistorie) offen — die bestehende Tag-Muskel-Silhouette (siehe [Tag-Muskel-Silhouette](Tag-Muskel-Silhouette)) zeigt bisher nur den heutigen Tag, nicht die Historie.
