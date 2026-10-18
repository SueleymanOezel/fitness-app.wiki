# Audit-Block 3c: 404-Seite, deutsche Login-Fehler, aria-label (PR #84)

Gemerged (`1920207`), deployed und live verifiziert. Letzter Teil von Block 3 („ehrliche Daten und Logik“) nach dem Mobile-Audit vom 13.10.2026.

## Was sich geändert hat

- **404:** Eine Catch-all-Route in der geschützten Gruppe zeigt `NotFoundPage` („Seite nicht gefunden“, Button „Zur Startseite“) statt eines leeren Bildschirms. Ausgeloggt führt jede Adresse weiter zum Login.
- **Login-Fehler:** `authFehlerText` (`src/lib/auth-errors.ts`) übersetzt Supabase-Fehlercodes (falsche Zugangsdaten, Konto existiert schon, E-Mail unbestätigt, schwaches Passwort, zu viele Versuche, keine Verbindung). Unbekannte Fehler zeigen eine allgemeine deutsche Meldung, nie den englischen Servertext. Gilt für Login, Registrierung und Google.
- **aria-label:** Die Mahlzeiten-Links auf der Ernährungsseite heißen „Frühstück, 150 kcal“ (Komma statt Gedankenstrich).

## Prüfung

162 Dateien / 1225 Tests grün, Lint und Typprüfung sauber, kein GSAP im Entry. Sicht-Prüfung der 404-Seite bei 390 px. Kein Subagent-Review. Die Fehlercodes sind nicht gegen die echte Supabase-Instanz geprüft; passt ein Code nicht, erscheint die allgemeine Meldung. Keine Migration.

## Einordnung

Damit ist Block 3 abgeschlossen. Als Nächstes: Block 4 (Performance, PWA, Security).
