# Visuelles & Interaktions-Redesign — Phase 1 „Fundament"

**Gemerged, deployed, live verifiziert — PR #73, Merge-Commit `5fd0737`, Stand 13.10.2026.**

**Ausgangslage:** Ein dritter impeccable-Critique gegen die Live-App (23.09.2026, voll authentifiziert) ergab 18/40. Nutzer-Feedback: die App wirke „hässlich und nicht interaktiv", gewünscht sind mehr Animation und Pop-ups statt Seitenwechsel; Mobile ist die Zielplattform. Daraus entstand ein architektonisches Redesign-Vorhaben. Spec: `docs/superpowers/specs/2026-09-23-visuelles-interaktions-redesign-design.md` (Richtung „Data-Forward Athlete": große tabellarische Zahlen, Ein-Akzent-Lock, GSAP lazy geladen, Reduced Motion Pflicht, Performance als harte Grenze). Rollout: Phase 1 Fundament → Phase 2 wirkungsvollste Screens → verbleibende Screens.

**Phase 1** (Plan `docs/superpowers/plans/2026-09-23-redesign-fundament-plan.md`, Subagent-Driven Development):
- `prefersReducedMotion()` (`src/lib/motion.ts`) und `loadGsap()` (`src/lib/gsap-loader.ts`) — GSAP liegt nie im initialen Bundle, sondern als eigener Chunk.
- Token `--nav-clearance` (`src/index.css`) plus `stickyActionClass` — behebt die verdeckte Primäraktion auf `/body` (P0 des Critiques).
- `Dialog` öffnet/schließt animiert (Scale + Fade), unter Reduced Motion sofort; bleibt schließbar, auch wenn der GSAP-Chunk nicht lädt.

**Review:** Finaler Whole-Branch-Review fand u. a. einen Critical-Fund (fehlendes `.catch` beim GSAP-Laden → Dialog auf Mobile unschließbar), in einer Fix-Runde behoben; zwei Punkte (`gsap.context()`-Cleanup, Nav-Abstand bei „Primäraktion ist letztes Element") wurden bewusst nach Phase 2 verschoben und dort erledigt, siehe [Redesign Phase 2a](Redesign-Phase-2a).

**Verifikation:** 1004 Tests, Lint, Typecheck, Build grün; live auf `/body` gemessen: Button endet bei 760,5 px, Nav beginnt bei 769,5 px.
