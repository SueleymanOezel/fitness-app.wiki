# Audit-Block 3b: Löschen bestätigen, Satz löschen, Körper-Datum, Ladefehler (PR #83)

Gemerged (`5ccbdda`), deployed und live verifiziert. Teil 3b von Block 3 („ehrliche Daten und Logik“) nach dem Mobile-Audit vom 13.10.2026.

## Was sich geändert hat

- **Einheitliches Lösch-Muster:** `ConfirmDelete` (Button plus Bestätigungs-Dialog) an allen Lösch-Stellen: Ernährungs-Eintrag, Körper-Eintrag, Foto, Plan, Übung aus Plan-Tag, Session, Übung aus laufender Session. Ein Fehler beim Löschen steht im Dialog, der Dialog bleibt offen. Entscheidung: Bestätigung statt Undo-Toast, weil Undo Soft-Delete im Client bräuchte und bei Plänen und Sessions mit abhängigen Zeilen heikel wäre.
- **Einzelnen Satz löschen:** „Satz löschen“ im `SetEditDialog` (`deleteSet` in `useWorkoutSession`). Sätze werden nicht umnummeriert; ein neuer Satz bekommt die höchste Nummer plus 1.
- **Körper-Datum:** Beim Bearbeiten wird die Zeile per `id` aktualisiert (`saveEntry(datum, values, id?)`). Gehört das neue Datum einem anderen Eintrag, wird mit „Für dieses Datum gibt es schon einen Eintrag.“ abgelehnt (`DatumBelegtError`, auch bei DB-Konflikt 23505). Ohne `id` bleibt es beim Upsert („Heute eintragen“).
- **Ladefehler statt Leerzustand:** `useWorkoutHistory`, `useActiveTrainingDay` und `useWorkoutPlans` liefern `error` und `reload`. `LoadError` (Meldung plus „Erneut versuchen“) steht auf Training, Historie und Pläne; die Home-Trainingskarte zeigt eine Meldung, ohne die anderen Karten zu sperren.

## Neue Bausteine

`ConfirmDelete`, `LoadError`, `DatumBelegtError`, `deleteSet`.

## Bewusst nicht dabei

Undo, Papierkorb, Mehrfachauswahl-Löschen, `deleteDay` (hat keine Oberfläche), Umnummerieren von Sätzen. Keine Migration.

## Prüfung

161 Dateien / 1220 Tests grün, Lint und Typprüfung sauber, kein GSAP im Entry. Sicht-Prüfung bei 390 px (Dialog, verschachtelter Satz-Dialog, genau ein DELETE nach Bestätigung, Fehlerzustand Historie), dabei einen Fund behoben (Dialog-Buttons nebeneinander statt volle Breite). Kein Whole-Branch-Review und keine Codex-Zweitmeinung.

## Verweise

- Spec: `docs/superpowers/specs/2026-10-18-loeschen-und-koerper-block3b-design.md`

## Einordnung

Als Nächstes: Block 3c (404-Route, deutsche Login-Fehler, `aria-label` an Mahlzeiten-Links), danach Block 4.
