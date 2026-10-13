# Redesign Phase 2a — Gemeinsame Bausteine

**Gemerged, deployed, live verifiziert — PR #74, Merge-Commit `faa5651`, Stand 13.10.2026.**

Erster Teil von Phase 2 des [Redesigns](Redesign-Fundament). Phase 2 wurde in vier Teile mit je eigenem Spec → Plan → Umsetzung zerlegt: **2a Gemeinsame Bausteine** (diese Seite), 2b Trainings-Session + Abschluss-Screen, 2c Übungskatalog/-Picker, 2d Home-Dashboard. Spec: `docs/superpowers/specs/2026-10-13-gemeinsame-bausteine-2a-design.md`, Plan: `docs/superpowers/plans/2026-10-13-gemeinsame-bausteine-2a-plan.md`.

**Nutzer-Entscheidungen:** Tap-Feedback per GSAP-Spring (nicht CSS-only), umgesetzt über eine Wrapper-Komponente (nicht über einen globalen Event-Listener), alle bestehenden Buttons und Links sofort umstellen plus ESLint-Regel gegen rohe `<button>`.

**Gebaut:**
- `attachPressFeedback` (`src/lib/press-feedback.ts`): Scale auf 0,96 beim Drücken, elastisches Zurückfedern beim Loslassen. Alle Ereignisse laufen über eine Promise-Kette, sodass ein Loslassen vor dem GSAP-Laden nie hängen bleibt; Reduced Motion wird zur Ereigniszeit gelesen; `:disabled`/`aria-disabled` bekommen kein Feedback; nach dem Loslassen wird das Inline-Transform entfernt.
- `usePressFeedback` (`src/lib/use-press-feedback.ts`): hängt das Feedback an ein Element und lädt den GSAP-Chunk einmalig im Leerlauf vor (nicht unter Reduced Motion).
- `Pressable` / `PressableLink` (`src/components/Pressable.tsx`) mit den Varianten `primary`, `secondary`, `danger`, `bare`; `Chip`, `BottomNav`-Tabs und der `Dialog`-Schließen-Button nutzen dasselbe Feedback.
- Umstellung von ~62 Buttons und ~43 Links in 31 Dateien per einmaligem Codemod mit Diff-Prüfung; acht Lösch-Aktionen nutzen jetzt die Variante `danger`.
- ESLint `no-restricted-syntax` verbietet rohe `<button>` außerhalb von `Pressable`.
- `main` reserviert unten auf jeder Seite `var(--nav-clearance)`.
- `/body`: Messwerte mit `statClass` (fett, `tabular-nums`), Beschriftungen mit dem leiseren `labelClass`.
- `Dialog` führt seine Tweens in einem `gsap.context()` und räumt ihn beim Unmount ab.

**Wichtigster Review-Fund:** Tailwind 4s `transition`-Utility animiert auch `transform`; die 150-ms-CSS-Transition dämpfte dadurch den GSAP-Spring auf fast allen Buttons. Ersetzt durch eine explizite Property-Liste ohne Transform.

**Verifikation:** 1037 Tests, Lint, Typecheck, Build grün; GSAP bleibt eigener Chunk (0 Vorkommen im Haupt-Bundle). Live gegen Produktion: Druck 0,96 nach 83 ms, Überschwingen auf 1,011, Ende ohne Rest-Transform; Nav-Abstand auf `/body`, `/profile` und `/training/session` (letztes Element „Training abschließen") jeweils sauber, Klick trifft das Element.

**Zurückgestellt:** Lint-Regel erfasst rohe `Link`/`NavLink` nicht; der `Dialog`-GSAP-Kontext sammelt Tweens bis zum Unmount.
