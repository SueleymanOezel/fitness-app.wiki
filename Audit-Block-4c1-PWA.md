# Audit-Block 4c-1: installierbare Offline-App, keine leeren Seiten beim Wechseln (PR #87)

Gemerged (`dd460f0`), deployed und live verifiziert. Erster Teil von 4c (PWA).

## Was sich geändert hat

- **Installierbar, ohne Browser-Leiste:** `public/manifest.webmanifest` (`display: standalone`, Hochformat, Theme/Hintergrund `#181920`, Icons 192/512 und maskable 512 aus dem Logo-Symbol), `apple-touch-icon`, iOS/Android-Meta-Tags, `viewport-fit=cover`, Safe-Area-Abstand oben im Header (`index.css`), `lang="de"`. Das Vite-Standard-Favicon ist durch das VitaLoop-Symbol (`favicon.png`) ersetzt.
- **Offline-Hülle:** Eigener Service Worker, keine neue Abhängigkeit. `pwa/sw.template.js` ist die Vorlage; das Vite-Plugin `serviceWorker()` (`vite.config.ts`) trägt `VERSION` (Hash über Vorlage, Dateiliste und die ungehashten Public-Dateien) und `PRECACHE` (alle gebauten Dateien inkl. der lazy Analyse-Chunks) ein und schreibt `dist/sw.js`. Navigation: Netz zuerst, offline oder nach 4 s Stillstand die gecachte `index.html`. Hashed Chunks und Icons: Cache zuerst, `ignoreVary` (sonst trifft der Cache bei `Vary: Origin` nie). Fremde Anfragen (Supabase, Bild-Hosts) laufen am Worker vorbei. Update: kein `skipWaiting`; die neue Version übernimmt, wenn alle Fenster geschlossen sind. Registrierung nur im Produktions-Build (`main.tsx`). Hinweis „Du bist offline“ in `AppLayout` (`useOnline`).
- **Keine leeren Seiten beim Menüwechsel:** `useSession` merkt sich die zuletzt bekannte Session (Modul-Variable, `vergissSession()` für Tests), vorher startete jede Seite bei „lädt, kein Nutzer“. Alle nackten „Lädt…“-Absätze (Seiten und lazy Analyse-Routen) sind durch `PageSkeleton`/`ChartSkeleton` ersetzt.
- `firebase.json`: PNG/WebP einen Tag gecacht; `sw.js` und Manifest bleiben `no-cache`.

## Prüfung

163 Dateien / 1242 Tests, Lint, Typprüfung. Playwright gegen `vite preview` und gegen die Live-Seite (Chrome): Worker installiert, Cache gefüllt, Reload ohne Netz zeigt die App (Home, Übungen, lazy Analyse), Offline-Hinweis erscheint, keine CSP-Fehler. Dabei im ersten Wurf zwei Fehler gefunden und behoben (`index.html` fehlte in der Cache-Liste, `Vary`-Header verhinderte Cache-Treffer). Live per `curl -I`: `sw.js`/Manifest `no-cache`, Manifest `application/manifest+json`. Nicht geprüft: echte Installation auf dem Handy, iOS-Statusleiste.

## Offen (4c-2)

Offline sind bisher nur Hülle und Seiten sichtbar, keine Daten (Supabase-Abfragen scheitern, Seiten bleiben im Skeleton oder Fehlerzustand). Nächster Schritt: zuletzt geladene Daten lokal merken und sofort zeigen, im Hintergrund aktualisieren. Offline Schreiben ist nicht vorgesehen.
