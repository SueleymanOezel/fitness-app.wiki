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
- [Phase 6 Nachschaerfung Plan 1 Design-Tokens](Phase-6-Nachschaerfung-Plan-1-Design-Tokens) — WCAG-Kontrast-Fix und Hover-/Press-/Fokus-Motion nach einem impeccable-Critique gegen die Live-App
- [Phase 6 Nachschaerfung Plan 2 Profil](Phase-6-Nachschaerfung-Plan-2-Profil) — Profilseite und Kalorienziel-Editor auf das Designsystem gehoben
- [Phase 6 Nachschaerfung Plan 3 Wall-of-Options](Phase-6-Nachschaerfung-Plan-3-Wall-of-Options) — Muskelgruppen-Chip-Filter und Button-Rangfolge bei den Mahlzeiten-Abschnitten
- [Home-Dashboard (P0/1)](Home-Dashboard) — Startseite bekommt echten Inhalt: Statuskarten plus drei optionale Graphen (Aktivitätsraster, Wochen-Kurzform, Trends)
- [Login-Redesign (P0/2)](Login-Redesign) — `/login` auf das Designsystem gehoben, VitaLoop-Logo, klare Button-Rangfolge
- [Icon-System-Integration](Icon-System-Integration) — eigenes 24-Icon-Set app-weit eingebunden, ersetzt lucide-react
- [P1 Layout-Haerten](P1-Layout-Haerten) — App-weites Layout von zentriert auf linksbündig, Bottom-Nav-Überdeckung behoben, Leerzustände bekommen Call-to-Actions
- [P2 Kontrast + Uebersetzung](P2-Kontrast-Uebersetzung) — WCAG-Kontrast-Fix beim Akzent-Lila, 17 Muskelgruppen ins Deutsche übersetzt
- [Geraete-Filter](Geraete-Filter) — Geräte-Filter-Chip-Reihe für die Übungsliste, analog zum Muskelgruppen-Filter
- [Uebungsdetails](Uebungsdetails) — Bild, Anleitung und Schwierigkeitsgrad je Übung, klickbare Zeile öffnet ein Detail-Popup
- [Uebungs-Uebersetzung](Uebungs-Uebersetzung) — alle 873 Übungsnamen und Anleitungen per DeepL ins Deutsche übersetzt
- [Uebungsauswahl-Redesign](Uebungsauswahl-Redesign) — Übungsauswahl im Trainingsplan-Editor: Bild, Mehrfachauswahl mit sticky Leiste, Gruppierung nach Muskelgruppe
- [Plan-Erstellungs-Assistent](Plan-Erstellungs-Assistent) — dreistufiger Assistent (Name → Häufigkeit → Plandauer) ersetzt die Ein-Feld-Form, plus Dashboard-Reminder nach Ablauf der Plandauer
- [Tag-Muskel-Silhouette](Tag-Muskel-Silhouette) — vereinfachtes Vorne/Hinten-Diagramm zeigt trainierte Muskelzonen eines Plan-Tages
- [Aktive-Satz-Anzeige](Aktive-Satz-Anzeige) — Liste bereits erfasster Sätze der offenen Übung während des Live-Trainings
- [Sitzungs-Uebungen](Sitzungs-Uebungen) — Übungen während einer laufenden Trainingseinheit hinzufügen/entfernen, ohne den Plan zu verändern
- [Motivations-Layer](Motivations-Layer) — Abschluss-Screen mit neuen persönlichen Rekorden und Trainings-Streak, plus Streak-Karte auf dem Home-Dashboard
- [Muskel-Fokus (T9)](Muskel-Fokus) — Silhouette mit Farbverlauf: wie oft jede Muskelzone im Zeitraum trainiert wurde
- [Barcode-Produkte RLS](Barcode-Produkte-RLS) — Produkte mit Barcode sind für niemanden mehr direkt änderbar, Korrekturen legen eine Kopie an
- [Konto-Loeschung](Konto-Loeschung) — DSGVO-Konto-Löschung inkl. Storage-Dateien per Edge Function
- [Redesign Fundament](Redesign-Fundament) — Motion-System (GSAP lazy, Reduced Motion), Nav-Abstand, animierter Dialog
- [Redesign Phase 2a](Redesign-Phase-2a) — einheitliches Tap-Feedback über Pressable, ESLint-Regel, Nav-Abstand auf allen Seiten, Zahlen-Typografie
- [Redesign Phase 2b](Redesign-Phase-2b) — Trainings-Session und Abschluss-Screen: Satz-Tabelle, Daumenzone, Feier-Sequenz, deutsche Übungsnamen
- [Redesign Phase 2c](Redesign-Phase-2c) — Übungskatalog und Übungsauswahl: einklappbarer Filter auf dem Handy, Suche oben, Unterzeilen, gestaffelte Listen
- [Audit-P0-Fix](Audit-P0-Fix) — Training ohne Profilgewicht abschließbar, Dezimalkomma im Satz-Formular (PR #77)
- [Audit-Block-1-Designsystem](Audit-Block-1-Designsystem) — einheitliches Designsystem: Basis-Layer entfernt, Rezepte, Flächen-Regel, alle Bereiche migriert (PR #78)
- [Audit-Block-2-Dashboards](Audit-Block-2-Dashboards) — Hero je Tab, Link-Listenkarten, Skeletons, Leerzustände, kompakte Listen (PR #81)
- [Audit-Block-3a-Saetze](Audit-Block-3a-Saetze) — ehrliche Sätze (Wiederholungen Pflicht), Sätze in der Session korrigieren, deutsche Übungsnamen (PR #82)
- [Audit-Block-3b-Loeschen](Audit-Block-3b-Loeschen) — Lösch-Bestätigung, Satz löschen, Körper-Datum per id, Ladefehler statt Leerzustand (PR #83)
- [Audit-Block-3c-Navigation](Audit-Block-3c-Navigation) — 404-Seite, deutsche Login-Fehler, aria-label (PR #84)
- [Audit-Block-4a-Datenbank](Audit-Block-4a-Datenbank) — RLS-Initplan, SECURITY-DEFINER-Rechte, FK-Indizes (PR #85, Migration 0014)
- [Audit-Block-4b-Performance](Audit-Block-4b-Performance) — leichtere Übungsliste, Zeilen begrenzt, Cache-Header (PR #86)
- [Audit-Block-4c1-PWA](Audit-Block-4c1-PWA) — installierbare Offline-App, Session-Merker und Skeletons statt leerer Seiten (PR #87)
- [Audit-Block-4c2-Daten-offline](Audit-Block-4c2-Daten-offline) — Daten sofort sichtbar und offline lesbar (PR #88)
- [Re-Audit-2026-10-18](Re-Audit-2026-10-18) — Re-Audit 19/40 und die Fixes daraus (Session, Ernährung, Zahlen, Rückblick, Kontrast)
- [Re-Audit-2026-10-23-Fixes](Re-Audit-2026-10-23-Fixes) — Fixes aus dem 26/40-Audit (Leiste in der Session, Home-Wochenkarte, Zurück-Pfeil, Analyse-Anpassen-Modus)
- [Re-Audit-2026-10-26](Re-Audit-2026-10-26) — 29/40, Fix-Runde Richtung 36/40 (Titel/Fokus, Begriffe, Training-Abschluss, …)
- [Runde-2026-10-24](Runde-2026-10-24) — iPhone-Fixes (angemeldet bleiben, Nav), Training schneller, Bereichsfarbe, Fixes aus zwei Re-Audits (27/40)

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

Ein anschließendes **impeccable-Critique** (dual-agent Design-Review + Detector/Browser-Evidenz) gegen die Live-App fand einen Design Health Score von 19/40: keinerlei CSS-Transitions/Hover/Active/Focus-States im gesamten Code und drei WCAG-AA-Kontrastfehler waren die Hauptursachen für ein als "langweilig"/"nicht interaktiv" empfundenes Ergebnis. Daraus entstand die **Phase-6-Nachschärfung**, drei Folge-Pläne, ohne die Farbpalette/Formensprache aus dem Referenzvideo zu ändern: [Plan 1](Phase-6-Nachschaerfung-Plan-1-Design-Tokens) (PR #45) behebt die drei Kontrastfehler und ergänzt Hover-/Press-/Fokus-Motion auf Buttons, `Chip`, `BottomNav` und dem Toast. [Plan 2](Phase-6-Nachschaerfung-Plan-2-Profil) (PR #46) hebt Profilseite und Kalorienziel-Editor auf das Designsystem — die einzigen beiden Seiten, die alle vier Bereichspläne bewusst ausgespart hatten. [Plan 3](Phase-6-Nachschaerfung-Plan-3-Wall-of-Options) (PR #47) ergänzt eine Muskelgruppen-Chip-Filterreihe auf `/training/exercises` und eine klare Button-Rangfolge bei den vier Mahlzeiten-Abschnitten. Alle drei gemerged, deployed und live verifiziert.

Ein zweiter **impeccable-Critique-Re-Run** gegen die Live-App (14/40, kein Rückschritt gegenüber 19/40 — dieser Lauf bewertete zusätzlich `/` und `/login`, die vorher nicht im Scope waren) fand fünf weitere Prioritäten, streng nacheinander abgearbeitet: **P0** — [Home-Dashboard](Home-Dashboard) (PR #48, die Startseite war bis dahin ein reiner Platzhalter) und [Login-Redesign](Login-Redesign) (PR #49, `/login` war von keinem Redesign-Durchgang angefasst). **P1** — [Layout-Härten](P1-Layout-Haerten) (PR #55): das App-weit zentrierte Layout (`text-align: center` auf `#root`) wurde die technische Hauptursache für fehlende visuelle Hierarchie identifiziert und auf linksbündig umgestellt, dazu die dauerhafte Bottom-Nav-Überdeckung an zwei Stellen behoben und Leerzustände bekamen Call-to-Actions. **P2** — [Kontrast + Übersetzung](P2-Kontrast-Uebersetzung) (PR #56): das Akzent-Lila scheiterte als Text-/Icon-Farbe an WCAG AA (neuer `--color-accent-text`-Token), und die 17 Muskelgruppen-Werte aus der importierten Übungsdatenbank waren unübersetzt in der deutschen UI. Dazwischen, außerhalb der Prioritätenliste, lieferte der Nutzer ein eigenes [Icon-System](Icon-System-Integration) (PR #50), das app-weit lucide-react ersetzt.

**Damit ist die gesamte P0→P2-Prioritätenliste aus dem zweiten Critique-Re-Run abgearbeitet.** Danach kamen drei Feature-Wünsche des Nutzers, alle gemerged, deployed und live verifiziert: [Geräte-Filter](Geraete-Filter) (PR #57), [Übungsdetails](Uebungsdetails) (PR #58, Bild/Anleitung/Schwierigkeitsgrad je Übung) und [Übungs-Übersetzung](Uebungs-Uebersetzung) (PR #59, alle 873 Übungen per DeepL ins Deutsche).

Beim Live-Test der Übungs-Übersetzung fiel dem Nutzer ein Problem in der Übungsauswahl beim Trainingsplan-Anlegen auf (Name doppelt, kein Bild) — daraus entstand [Übungsauswahl-Redesign](Uebungsauswahl-Redesign) (PR #60, Bild + Mehrfachauswahl + Gruppierung nach Muskelgruppe), das erste von vier Teilen eines größeren, vom Nutzer gewünschten Umbaus der Plan-Erstellung. Alle vier Teile sind inzwischen abgeschlossen: Pfund→kg in den übersetzten Anleitungen (PR #61), [Plan-Erstellungs-Assistent](Plan-Erstellungs-Assistent) (PR #62, dreistufiger Assistent ersetzt die Ein-Feld-Form), [Tag-Muskel-Silhouette](Tag-Muskel-Silhouette) (PR #63, vereinfachtes Vorne/Hinten-Diagramm).

Danach begann eine **Wettbewerbsanalyse** (Feature-Lücken-Recherche gegen eine nicht namentlich genannte Referenz-App, siehe „Wettbewerber-Referenzen" in `CLAUDE.md`) mit sechs identifizierten Punkten, vom Nutzer priorisiert. Umgesetzt bisher: [Aktive-Satz-Anzeige](Aktive-Satz-Anzeige) (PR #64, Punkt „aktive Satz-Anzeige während des Trainings") und [Motivations-Layer](Motivations-Layer) (PR #66, Punkt 5 — PR-Tracking, Streak, Abschluss-Screen als ein zusammenhängendes Vorhaben). Dazwischen, außerhalb der Prioritätenliste, kam ein eigenständiger Nutzer-Wunsch: [Sitzungs-Uebungen](Sitzungs-Uebungen) (PR #65, Übungen während einer laufenden Trainingseinheit ändern, ohne den Plan zu beeinflussen).

Punkt 4 der Wettbewerbsanalyse ist mit [Muskel-Fokus (T9)](Muskel-Fokus) (PR #67) erledigt. Danach folgten Sicherheits- und Tooling-Arbeiten: der [Barcode-Produkte-RLS-Fix](Barcode-Produkte-RLS) (Migration `0012`) und die [Konto-Löschung](Konto-Loeschung) (PR #68, Migration `0013`, Edge Function), beide gegen Produktion verifiziert.

Ein dritter **impeccable-Critique** (23.09.2026, 18/40) führte zu einem **visuellen & Interaktions-Redesign** mit GSAP-Motion: [Phase 1 Fundament](Redesign-Fundament) (PR #73) und [Phase 2a Gemeinsame Bausteine](Redesign-Phase-2a) (PR #74, einheitliches Tap-Feedback für alle Buttons und Links) sind gemerged, deployed und live verifiziert; [Phase 2b Trainings-Session + Abschluss-Screen](Redesign-Phase-2b) (PR #75) und [Phase 2c Übungskatalog und Übungsauswahl](Redesign-Phase-2c) (PR #76) sind gemerged und deployed.

**Noch offen:** Redesign Phase 2b (Trainings-Session + Abschluss-Screen), 2c (Übungskatalog/-Picker), 2d (Home-Dashboard), danach „Vorhaben B" (reine Logik-Fixes: `lang="de"`, stille Validierung im Plan-Assistenten, Dezimal-Locale, Übersetzungs-Leck, unbehandelte Routen). Aus der Wettbewerbsanalyse sind die Punkte 1/2/3/6 noch nicht priorisiert. Danach Phase 7 (Härtung: OWASP-Durchlauf, Penetration-Tests, PWA-Feinschliff).
