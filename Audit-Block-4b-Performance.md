# Audit-Block 4b: Performance (PR #86)

Gemerged (`78c6855`), deployed und live verifiziert. Zweiter Teil von Block 4 (Performance, PWA, Security).

## Was sich geändert hat

- **Übungsliste ca. 80 % kleiner:** `useExercises` lädt nur die Listenspalten (vorher `select('*')`: rund 1,4 MB für 874 Übungen, davon rund 1,15 MB Anleitungen). `useExerciseInstructions` lädt die Anleitung einer Übung erst, wenn der Detail-Dialog aufgeht (Deutsch zuerst, sonst Englisch; Lade- und Fehlerzustand im Dialog). Wirkt auf Übungen, Plan-Editor und Live-Session, die alle den Katalog laden.
- **Zeilen begrenzt:** Katalog und Übungsauswahl rendern die ersten 50 Treffer (`useVisibleCount`), „Mehr anzeigen (N weitere)“ lädt weitere; ein neuer Suchbegriff oder Filter beginnt wieder oben. Suche und Filter laufen über die ganze Liste. Das hält die Zahl der Bild-Anfragen an den fremden Bild-Host klein. Die Bilder selbst werden nicht verkleinert (das ginge nur über einen Bild-Proxy mit Fremddienst und CSP-Änderung).
- **Doppelte Profil-Anfrage weg:** `useChartSelectionFor(profile)` für Seiten, die das Profil schon halten (Home, Ernährung, Ernährungs-Analyse). `useChartSelection(userId)` bleibt für die übrigen.
- **Cache-Header** (`firebase.json`): `/assets/**` `public, max-age=31536000, immutable` (Dateinamen tragen den Hash), Logo und Favicon einen Tag, alles andere `no-cache`. Letzteres schließt SPA-Routen ein, die `index.html` liefern; der Firebase-Standard (1 h) ließe nach einem Deploy alten Code auf gelöschte Hash-Dateien zeigen.
- `index.html`: `lang="de"`.

## Prüfung

163 Dateien / 1240 Tests, Lint, Typprüfung, kein GSAP im Entry. Sicht-Prüfung bei 390 px (50 → 100 Zeilen, Detail lädt die Anleitung einzeln). Live per `curl -I`: `/` und `/training` `no-cache`, Entry-Asset `immutable`, Logo 1 Tag, `lang="de"`, Marker „Mehr anzeigen“ im Live-Bundle. Kein Subagent-Review, keine Migration.

## Einordnung

Als Nächstes: 4c PWA (Manifest, Service Worker).
