# Audit-Block 4c-2: Daten sofort sichtbar und offline lesbar (PR #88)

Gemerged (`4dc37ee`), deployed und live verifiziert. Zweiter Teil von 4c und damit Abschluss von Block 4.

## Was sich geändert hat

Die wichtigsten Lese-Hooks merken ihre letzten Daten je Nutzer in `localStorage` und zeigen sie sofort, während im Hintergrund neu geladen wird (Stale-while-revalidate):
`useProfile`, `useFoodEntries` (eine Kopie je lokalem Tag), `useBodyMetrics`, `useActiveTrainingDay`, `useTrainingStreak` (gemerkt werden die Zeitstempel, Streak und Tage werden für heute neu berechnet), `useWorkoutHistory`, `useWorkoutPlans`, `useExercises`.

- **Bausteine:** `src/lib/stale-cache.ts` (`cacheLesen`/`cacheSchreiben`/`cacheLeeren`, Schlüssel `vl-cache:<userId>:<name>`, Varianten nach `@` ersetzen ältere derselben Basis, alles in try/catch) und `src/hooks/use-stale-state.ts` (`gelungen`/`gescheitert`).
- **Menüwechsel, Kaltstart:** mit Kopie `loading=false`, kein Platzhalter.
- **Offline:** scheitert das Laden und es gibt eine Kopie, bleibt sie stehen und der Fehlerzustand bleibt aus. Ohne Kopie unverändert (Fehlerzustand). Hinweis „Du bist offline“ aus 4c-1.
- **Datenschutz:** `useSession` ruft bei `SIGNED_OUT` `cacheLeeren()`. Die Daten liegen unverschlüsselt im Gerätespeicher, wie das Anmelde-Token. Ein voller oder gesperrter Speicher wird abgefangen.
- Tests: `test-setup.ts` leert `localStorage` nach jedem Test.
- Lint-Eigenheit: `react-hooks/set-state-in-effect` schlägt bei mehreren `setError`-Aufrufen in `reload()` an; die Hooks setzen den Fehlerzustand deshalb mit einem einzigen Aufruf (`const fehlerAnzeigen = … ; setError(fehlerAnzeigen)`).

## Bewusst nicht dabei

Offline Schreiben (Warteschlange), die Analyse-Graphen, die laufende Training-Session und der Plan-Editor laden weiter live. Kein Größenlimit außer dem Browser-Kontingent (Hinweis im Code: IndexedDB, falls eine Liste über rund 1 MB wächst).

## Prüfung

165 Dateien / 1256 Tests, Lint, Typprüfung. Playwright gegen `vite preview` (gemockte Antworten, 400 ms Latenz) und gegen die Live-Seite: Erstbesuch Skeleton, danach sofort Daten, Neuladen offline zeigt Daten und Hinweis. Kein Subagent-Review. Nicht geprüft: Installation und Statusleiste auf dem echten Handy.

## Einordnung

Block 4 (Datenbank, Performance, PWA) ist damit abgeschlossen. Der Audit-Fixplan (Blöcke 1 bis 4) ist komplett.
