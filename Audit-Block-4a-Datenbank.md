# Audit-Block 4a: Datenbank-Advisor-Funde (PR #85)

Gemerged (`90b054e`), Migration `0014` auf Produktion angewendet und verifiziert. Erster Teil von Block 4 (Performance, PWA, Security).

## Was sich geändert hat

- **19× `auth_rls_initplan`:** Alle Policies verwenden `(select auth.uid())` statt `auth.uid()` (einmal je Statement statt je Zeile ausgewertet). Prädikate, Rollen und `with check` sind unverändert (`alter policy`, kein Drop).
- **SECURITY DEFINER:** `handle_new_user()` und die Plattform-Funktion `rls_auto_enable()` sind für `anon` und `authenticated` nicht mehr über `/rest/v1/rpc` aufrufbar. Trigger und Event-Trigger laufen weiter. Eine Existenzprüfung fängt ab, dass `rls_auto_enable()` in einer nur aus Migrationen gebauten DB fehlt.
- **6 unindizierte Fremdschlüssel:** `exercises.created_by`, `products.created_by`, `food_entries.product_id`, `exercise_id` in `workout_plan_day_exercises`, `workout_session_exercises` und `workout_session_sets`.

## Prüfung

163 Dateien / 1231 Tests grün (Textprüfung der Migration). Nach dem Merge gegen Produktion geprüft: `0014` in der Migrationsliste, 19 Policies mit `select auth.uid()`, 6 Indizes vorhanden, beide Security-Advisor-Funde zu SECURITY DEFINER weg. Echte Registrierung gegen die Auth-API: Profilzeile wird weiterhin vom Trigger angelegt, der RPC-Aufruf von `handle_new_user` liefert 404, Wegwerf-Konten über `delete-account` wieder gelöscht.

## Offen

- **Leaked-Password-Protection** bleibt aus: Supabase bietet sie nur ab dem Pro-Plan, das Projekt läuft auf Free. Bewusst akzeptiert; der Advisor-Fund bleibt stehen. Bei einem Wechsel auf Pro unter Authentication → Sign In / Providers → Email einschalten.
- Der Performance-Advisor meldet nach dem Lauf nur noch „Unused Index“ (INFO, 7 Stück, darunter die frisch angelegten, die noch keine Abfrage gesehen haben). `auth_rls_initplan` und die unindizierten Fremdschlüssel sind weg. Alte, nie genutzte Indizes zu entfernen lohnt bei diesen kleinen Tabellen nicht.

## Einordnung

Als Nächstes: 4b Performance (Katalog-Virtualisierung, kleinere Bilder, doppelte Requests, Cache-Header), danach 4c PWA.
