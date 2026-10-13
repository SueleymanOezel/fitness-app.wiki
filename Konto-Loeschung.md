# Konto-Löschung (DSGVO)

**Gemerged, deployed, Ende-zu-Ende gegen Produktion verifiziert — PR #68, Stand 22.09.2026.**

Architektonisches Vorhaben. Spec: `docs/superpowers/specs/2026-09-22-konto-loeschung-design.md`, Plan: `docs/superpowers/plans/2026-09-22-konto-loeschung-plan.md`. Umgesetzt per Subagent-Driven Development, vier Tasks plus finaler Whole-Branch-Review mit Fix-Runde (CORS, Storage-Pagination über 100 Dateien, `signOut` nach der Löschung, Fehlerbehandlung).

**Bausteine:**
- Migration `0013_account_deletion_cascade.sql`: `created_by` auf den geteilten Tabellen `products`/`exercises` wird beim Löschen eines Kontos auf `null` gesetzt (`on delete set null`) — geteilte Daten überleben „herrenlos". Alle übrigen Tabellen räumen sich über die bestehenden `on delete cascade`-Fremdschlüssel auf.
- Supabase Edge Function `supabase/functions/delete-account/`: entfernt zuerst alle Storage-Dateien des Nutzers (Fortschrittsfotos, paginiert), dann `auth.admin.deleteUser()`. `verify_jwt: true`, CORS-Preflight live geprüft. 7/7 Deno-Tests grün.
- UI auf `/profile`: „Konto löschen" mit Bestätigungsdialog (exaktes Eintippen von `LÖSCHEN`), danach Abmeldung und Weiterleitung zu `/login`.

**Ende-zu-Ende-Test:** Wegwerf-Konto mit Plan, Ernährungseintrag und drei Fotos angelegt und gelöscht. Danach per Supabase-MCP geprüft: `auth.users`, `profiles`, `workout_plans`, `food_entries`, `body_photos` je 0 Zeilen, alle drei Storage-Objekte tatsächlich aus dem Bucket entfernt; ein selbst angelegtes Produkt existiert weiter mit `created_by = null`.
