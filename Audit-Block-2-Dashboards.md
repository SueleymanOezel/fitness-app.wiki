# Audit-Block 2: Hochwertige Dashboards (PR #81)

Gemerged (`45a4a3d`), deployed und live verifiziert. Teil 2 von 4 der Audit-Fixes nach dem Mobile-Audit vom 13.10.2026: Die vier Tab-Startseiten wirkten wie gestapelte Textlinks und gleich aussehende Karten, „Lädt…“ war nur Text.

## Was sich geändert hat

- **Hero je Tab** mit heutigem Status und genau einer Hauptaktion:
  - Home: Kennzahlen (Streak, Gewicht), Trainings-Hero „Zum Training“, Kalorien-Karte mit Ring.
  - Training: Wochenstreifen Mo–So (trainiert, heute), Hero mit Plan und Tagesname, „Training starten“.
  - Ernährung: Ring mit „kcal übrig“, Makro-Kacheln mit Anteil an der Energie, „Eintrag hinzufügen“ öffnet einen Dialog mit Abschnitts-Chips (Vorbelegung nach Tageszeit: vor 10 Uhr 1., bis 15 Uhr 2., bis 21 Uhr 3., danach 4. Abschnitt).
  - Körper: Gewicht groß mit Änderung, „Heute eintragen“; die übrigen Werte als eine Listenkarte.
- **Link-Listenkarte** statt gestapelter Textlinks auf allen vier Dashboards.
- **Skeletons** (`PageSkeleton`, `ChartSkeleton`) statt „Lädt…“ auf den Dashboards, vier Listenseiten und den Chart-Listen; sr-only-Text „Lädt…“ in einem `role="status"`. Das Pulsieren ist reines CSS und unter reduzierter Bewegung aus.
- **Leerzustände mit Ausweg** (`EmptyState`) statt toter Sätze; bei einem Ladefehler erscheint kein „noch keine Einträge“.
- **Kompakte Listen**: Trainingshistorie, Pläne, Körper-Verlauf und Ernährungs-Einträge sind eine Karte mit Trennlinien statt einer Karte pro Zeile.
- **Reste aus Block 1**: 24 px zwischen Chart-Karten, `gap` statt `space-y` in Übungsauswahl und Satzliste, keine leere Mahlzeiten-Karte mehr.
- **Sprache**: „kcal verbraucht“ für Gegessenes ist auf Home und Ernährung durch „kcal übrig“ und „gegessen“ ersetzt.

## Neue Bausteine

`PageHero`, `StatStrip`, `WeekStrip`, `ProgressRing` (CSS-Füllung, kein GSAP), `LinkListCard`, `Skeleton`/`PageSkeleton`/`ChartSkeleton`, `EmptyState`, `QuickAddDialog`. Reine Logik: `kalorienStatus`, `abschnittFuerUhrzeit`, `wochenStreifen`. Primäre `PressableLink` sind jetzt volle Breite wie der Button.

## Prüfung

Volllauf grün, Lint und Typprüfung sauber, kein GSAP im Entry-Chunk. Sicht-Prüfung bei 390 px mit Fixture-Daten auf allen vier Tabs, leerem Konto, Skeleton und Dialog; dabei zwei Funde behoben (primäre Links nur als Pille, Chips im Dialog ohne Fläche). Keine Migration.

## Verweise

- Spec: `docs/superpowers/specs/2026-10-18-hochwertige-dashboards-block2-design.md`
- Plan: `docs/superpowers/plans/2026-10-18-hochwertige-dashboards-block2-plan.md`

## Einordnung

Als Nächstes: Block 3 (ehrliche Daten und Logik), danach Block 4 (Performance, PWA, Security).
