# fitness-app

Progressive Web App, die Training und Ernährung kombiniert. Tech-Stack: React + Vite + TypeScript, Supabase (Postgres, Auth, RLS).

## Seiten

- [Architecture](Architecture) — vollständiges Architekturkonzept: Datenbankschema, REST-API-Endpunkte, UI/UX-Konzept, OWASP-Checkliste
- [Domain Model](Domain-Model) — Domänenmodell & ERD, live gepflegt bei jeder Schema-Änderung
- [Phase 1 Design Spec](Phase-1-Design-Spec) — Grundgerüst & Security-Basis
- [Phase 1 Implementation Plan](Phase-1-Implementation-Plan) — Task-für-Task-Plan zu Phase 1
- [Phase 2 Design Spec](Phase-2-Design-Spec) — Ernährungsbereich
- [Phase 2 Implementation Plan](Phase-2-Implementation-Plan) — Task-für-Task-Plan zu Phase 2

## Status

Phase 1 (Grundgerüst & Security-Basis) ist abgeschlossen: Projekt-Scaffold, Auth, DB-Schema mit RLS, CI/CD (Semgrep, npm audit, ZAP), gemerged und in Produktion deployed.

Phase 2 (Ernährungsbereich) ist gemerged: Barcode-Scan, Open-Food-Facts-Lookup mit lokalem Produkt-Cache, manuelle Produkteingabe, Kalorienziel nach Mifflin-St-Jeor und das Ernährungs-Dashboard. Offen ist die manuelle Verifikation gegen echte Kamera und Produktionsinstanz.

Nächste Phase: Trainingsbereich (Trainingspläne, Live-Modus, Kalorienberechnung über MET-Werte).
