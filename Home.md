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

## Status

Phase 1 (Grundgerüst & Security-Basis) ist abgeschlossen: Projekt-Scaffold, Auth, DB-Schema mit RLS, CI/CD (Semgrep, npm audit, ZAP), gemerged und in Produktion deployed.

Phase 2 (Ernährungsbereich) ist abgeschlossen und gegen die Produktionsinstanz verifiziert: Barcode-Scan (auch am Handy), Open-Food-Facts-Lookup mit lokalem Produkt-Cache, manuelle Produkteingabe, Kalorienziel nach Mifflin-St-Jeor und das Ernährungs-Dashboard. Nachgereicht wurden eine eigene Eintragsliste unter `/nutrition/entries`, das Bearbeiten von Einträgen und Produkten sowie die Gliederung nach Mahlzeiten-Abschnitten.

Phase 3 (Trainingsbereich) ist gemerged (PR #21): Übungsdatenbank mit MET-Werten, Trainingspläne mit mehreren benannten Tagen, automatische Tag-Rotation, Live-Trainingsmodus mit Pausen-Timer, Kalorienberechnung über MET × Gewicht × Dauer und die Trainingshistorie mit nachträglicher Satz-Korrektur.

Phase 3 ist **abgeschlossen und gegen die Produktionsinstanz verifiziert**: 873 Übungen importiert, alle neun Verifikationsschritte grün (Plan mit zwei Tagen, Rotation über beide Tage, Live-Session mit Pausen-Timer, Kalorienberechnung, Historie mit Korrektur und Löschen, Verhalten ohne Gewicht im Profil).

**Bewusst offen gelassen:** keine Rückfrage vor dem Löschen von Plan oder Session; Bundle über der Warnschwelle (Code-Splitting gehört in Phase 5); eine Session ganz ohne Sätze schreibt `0` statt `null`; die Trainingsseiten sind noch ungestylt; nach dem letzten Zielsatz zeigt das Satzformular während der Pause „Satz 3 von 2".

Nächste Phase: Körperbereich & Health-Integration (Körper-Dashboard, Gewicht, Umfänge, Fortschrittsfotos).
