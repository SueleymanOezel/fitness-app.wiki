# fitness-app

Progressive Web App, die Training und Ernährung kombiniert. Tech-Stack: React + Vite + TypeScript, Supabase (Postgres, Auth, RLS).

## Seiten

- [Architecture](Architecture) — vollständiges Architekturkonzept: Datenbankschema, REST-API-Endpunkte, UI/UX-Konzept, OWASP-Checkliste
- [Domain Model](Domain-Model) — Domänenmodell & ERD, live gepflegt bei jeder Schema-Änderung
- [Phase 1 Design Spec](Phase-1-Design-Spec) — Grundgerüst & Security-Basis
- [Phase 1 Implementation Plan](Phase-1-Implementation-Plan) — Task-für-Task-Plan zu Phase 1
- [Phase 2 Design Spec](Phase-2-Design-Spec) — Ernährungsbereich
- [Phase 2 Implementation Plan](Phase-2-Implementation-Plan) — Task-für-Task-Plan zu Phase 2
- [Phase 3 Design Spec](Phase-3-Design-Spec) — Trainingsbereich
- [Phase 3 Implementation Plan](Phase-3-Implementation-Plan) — Task-für-Task-Plan zu Phase 3
- [Phase 4 Design Spec](Phase-4-Design-Spec) — Körperbereich
- [Phase 4 Implementation Plan](Phase-4-Implementation-Plan) — Task-für-Task-Plan zu Phase 4
- [Phase 5 Design Spec](Phase-5-Design-Spec) — Analysebereich
- [Phase 5 Plan 1 Fundament](Phase-5-Plan-1-Fundament) — Task-für-Task-Plan zum Fundament plus drei Graphen
- [Phase 5 Plan 2a Trainingsgraphen](Phase-5-Plan-2a-Trainingsgraphen) — Task-für-Task-Plan zu den restlichen sieben Trainingsgraphen
- [Phase 5 Plan 2b Ernaehrungsgraphen](Phase-5-Plan-2b-Ernaehrungsgraphen) — Task-für-Task-Plan zu den restlichen fünf Ernährungsgraphen
- [Phase 5 Plan 2c Koerpergraphen](Phase-5-Plan-2c-Koerpergraphen) — Task-für-Task-Plan zu den restlichen vier Körpergraphen
- [Phase 6 Design Spec](Phase-6-Design-Spec) — Design-System: Farb-Tokens, Kernkomponenten, Farbzuordnung für alle 19 Graphen, Struktur je Bereich
- [Phase 6 Plan 1 Fundament](Phase-6-Plan-1-Fundament) — Task-für-Task-Plan zu Tailwind-Setup, Karte/Button/Chip, Navigation, Toast, Dialog
- [Phase 6 Plan 2a Training](Phase-6-Plan-2a-Training) — Task-für-Task-Plan zur Umstellung aller sieben Trainingsseiten auf das neue Design
- [Phase 6 Plan 2b Ernaehrungsbereich](Phase-6-Plan-2b-Ernaehrungsbereich) — Task-für-Task-Plan zur Umstellung von Dashboard, Eintragsliste und Barcode-/Produktsuche-Kette
- [Phase 6 Plan 2c Koerper](Phase-6-Plan-2c-Koerper) — Task-für-Task-Plan zur Umstellung von Dashboard (2-spaltige Karten-Grid), Verlaufsliste und Fortschrittsfotos
- [Phase 6 Plan 2d Analyse-Seiten](Phase-6-Plan-2d-Analyse-Seiten) — Task-für-Task-Plan zur Design-Farbpalette für alle 19 Analyse-Graphen und die Umstellung von ChartFrame/ZeitraumSwitch
- [Phase 6 Nachschaerfung Plan 1 Design-Tokens](Phase-6-Nachschaerfung-Plan-1-Design-Tokens) — Task-für-Task-Plan zum WCAG-Kontrast-Fix und Hover-/Press-/Fokus-Motion nach einem impeccable-Critique gegen die Live-App

## Status

Phase 1 (Grundgerüst & Security-Basis) ist abgeschlossen: Projekt-Scaffold, Auth, DB-Schema mit RLS, CI/CD (Semgrep, npm audit, ZAP), gemerged und in Produktion deployed.

Phase 2 (Ernährungsbereich) ist abgeschlossen und gegen die Produktionsinstanz verifiziert: Barcode-Scan (auch am Handy), Open-Food-Facts-Lookup mit lokalem Produkt-Cache, manuelle Produkteingabe, Kalorienziel nach Mifflin-St-Jeor und das Ernährungs-Dashboard. Nachgereicht wurden eine eigene Eintragsliste unter `/nutrition/entries`, das Bearbeiten von Einträgen und Produkten sowie die Gliederung nach Mahlzeiten-Abschnitten.

Phase 3 (Trainingsbereich) ist gemerged (PR #21): Übungsdatenbank mit MET-Werten, Trainingspläne mit mehreren benannten Tagen, automatische Tag-Rotation, Live-Trainingsmodus mit Pausen-Timer, Kalorienberechnung über MET × Gewicht × Dauer und die Trainingshistorie mit nachträglicher Satz-Korrektur.

Phase 3 ist **abgeschlossen und gegen die Produktionsinstanz verifiziert**: 873 Übungen importiert, alle neun Verifikationsschritte grün (Plan mit zwei Tagen, Rotation über beide Tage, Live-Session mit Pausen-Timer, Kalorienberechnung, Historie mit Korrektur und Löschen, Verhalten ohne Gewicht im Profil).

**Bewusst offen gelassen:** keine Rückfrage vor dem Löschen von Plan oder Session; Bundle über der Warnschwelle (Code-Splitting gehört in Phase 5); eine Session ganz ohne Sätze schreibt `0` statt `null`; die Trainingsseiten sind noch ungestylt; nach dem letzten Zielsatz zeigt das Satzformular während der Pause „Satz 3 von 2".

Phase 4 (Körperbereich) ist gemerged (PR #26): Gewicht, fünf Umfänge und Körperfettanteil pro Tag, ein Dashboard mit aktuellen Werten und Veränderung, eine Verlaufsliste zum Korrigieren und Löschen sowie Fortschrittsfotos in einem privaten Storage-Bucket, sichtbar nur über kurzlebige signierte Links. Die Bilder verkleinert der Browser vor dem Hochladen, ohne zusätzliche Abhängigkeit. `profiles.aktuelles_gewicht` folgt automatisch dem Eintrag mit dem neuesten Datum — davon hängen Kalorienziel und Trainingskalorien ab.

**Gegen die Produktionsinstanz verifiziert**, alle zehn Schritte grün: Kalorienziel folgt dem Gewicht, ein Eintrag mit früherem Datum lässt das Profilgewicht unverändert, das Löschen des neuesten Eintrags zieht es zurück, Fotos werden vor dem Hochladen von 3000×2000 auf 1600×1067 verkleinert, die signierte URL funktioniert und derselbe Pfad ohne Signatur wird abgewiesen, gelöschte Fotos verschwinden auch aus dem Bucket.

**Bewusst offen gelassen:** `formatDate` steht wortgleich in drei Seiten; das Ändern des Datums beim Korrigieren kann einen anderen Eintrag desselben Tages überschreiben; das Foto-Löschen fragt nicht nach und hat keinen Schutz gegen Doppelklick.

Phase 5 (Analysebereich) ist mit allen vier Plänen gemerged. **Plan 1** (PR #27) bringt das Fundament — je Bereich eine Unterseite `/analyse` mit Zeitraum-Umschalter, ein Häkchen am Graphen heftet ihn ans Dashboard, die Auswahl liegt im Profil. Enthalten sind T1 Trainingsfrequenz, E1 Kalorien pro Tag gegen Ziel und K1 Gewichtsverlauf mit zeitgewichteter Trendlinie. **Plan 2a** (PR #33) bringt die restlichen sieben Trainingsgraphen: T2 Kraftverlauf je Übung (Epley 1RM), T3 Volumen je Übung, T4 bestes Satzgewicht, T5 Wiederholungen je Satz, T6 Volumen je Muskelgruppe, T7 Dauer/Kalorien je Session, T8 persönliche Rekorde. **Plan 2b** (PR #38) bringt die restlichen fünf Ernährungsgraphen: E2 Makro-Verteilung heute (Energie- statt Gramm-Anteile), E3 Makro-Verlauf, E4 Kalorien je Mahlzeiten-Abschnitt, E5 Wochenschnitt, E6 Kalorienbilanz (Aufnahme minus Trainingsverbrauch). **Plan 2c** (PR #39) bringt die restlichen vier Körpergraphen: K2 Umfänge im Verlauf, K3 Änderungsrate (kg/Woche aus der K1-Trendlinie), K4 Gewicht über Kalorien (Wochenaggregate als Punktwolke), K5 Fortschrittsfotos als Zeitleiste. Damit stehen alle 19 geplanten Graphen. Die Dashboards zeigen fest 90 Tage und lösen keine Abfrage aus, solange nichts angehakt ist.

Der Home-Bereich ist bewusst ausgenommen: die Startseite ist noch ein Platzhalter und die Tabelle für Trainings- und Ruhetage wird von keiner Stelle beschrieben, die geplanten Home-Graphen hätten also weder Dashboard noch Daten. Das wird ein eigenes Vorhaben.

Die manuelle Verifikation gegen die Produktionsinstanz ist für **alle vier Pläne** abgeschlossen (27.08.2026, 29.08.2026, 04.09.2026 bzw. 05.09.2026, je alle Schritte grün). Der Analysebereich ist damit vollständig fertig.

Phase 6 (Design) ist in Arbeit: ein komplettes visuelles Redesign für Training, Ernährung, Körper und die drei Analyse-Seiten nach dem Vorbild eines vom Nutzer bereitgestellten Referenzvideos — Karten statt Listenzeilen, eine feste dunkle Farbpalette, natives `<dialog>` für Popups, ein Toast-System für kurzlebige Rückmeldungen. Home bleibt bewusst außen vor (eigenes künftiges Vorhaben). **Plan 1** (PR #40) baut das Fundament: Tailwind CSS, die sechs wiederverwendbaren Design-Bausteine (Karte, Buttons, Chip, Navigation, Toast, Dialog). **Plan 2a** (PR #41) stellt alle sieben Trainingsseiten auf diese Bausteine um. **Plan 2b** (PR #42) stellt das Ernährungs-Dashboard, die Eintragsliste und die Barcode-/Produktsuche-Kette um — mit einer bewussten Umkehrung gegenüber Training: Schreibfehler bleiben hier inline statt Toast, weil die betroffenen Formulare in einem offen bleibenden Dialog liegen und ein Toast hinter einem offenen `<dialog>` unsichtbar wäre. **Plan 2c** (PR #43) stellt Körper-Dashboard (die sieben Messwerte als 2-spaltige Karten-Grid, Spec-Vorgabe wörtlich), Verlaufsliste (ein geteilter Bearbeiten-Dialog statt einem je Zeile) und Fortschrittsfotos um — mit einer weiteren bewussten Abweichung: die Hinweise bei einem nur teilweise fehlgeschlagenen Speichern/Löschen (Eintrag gespeichert, aber Profilgewicht nicht nachgezogen) werden hier zum Toast statt inline, weil die aufrufende Seite den Dialog dabei bereits schließt, bevor der Hinweis erscheint — der echte Schreibfehler bleibt weiterhin inline. **Plan 2d** (PR #44) trägt die Design-Farbpalette auf alle 19 Analyse-Graphen auf und stellt die geteilten Bausteine `ChartFrame`/`ZeitraumSwitch` auf Karte/Chip um — reine Farb- und Komponentenumstellung, keine Struktur- oder Layoutänderung. Damit ist **Phase 6 (Design) vollständig**: alle fünf Pläne gemerged, gegen die volle Testsuite grün und live deployed.

Ein anschließendes **impeccable-Critique** (dual-agent Design-Review + Detector/Browser-Evidenz) gegen die Live-App fand einen Design Health Score von 19/40: keinerlei CSS-Transitions/Hover/Active/Focus-States im gesamten Code und drei WCAG-AA-Kontrastfehler waren die Hauptursachen für ein als "langweilig"/"nicht interaktiv" empfundenes Ergebnis. Daraus entstand die **Phase-6-Nachschärfung**, drei Folge-Pläne (Tokens → Profil nachziehen → Wall-of-Options), ohne die Farbpalette/Formensprache aus dem Referenzvideo zu ändern. **Plan 1** (PR #45) behebt die drei Kontrastfehler (`--color-text-muted` korrigiert, neuer `--color-on-bright`-Token) und ergänzt Hover-/Press-/Fokus-Motion auf Buttons, `Chip`, `BottomNav` und dem Toast über einen geteilten `interactiveClass`-Export — gemerged, deployed und gegen die Live-App verifiziert (0 statt vorher 6 Kontrastfunde).

Nächster Schritt: Plan 2 (Profil nachziehen), danach Plan 3 (Wall-of-Options), danach die Härtungsphase (vollständiger OWASP-Durchlauf, Penetration-Tests, PWA-Feinschliff) — dafür existiert noch keine Spec/Plan.
