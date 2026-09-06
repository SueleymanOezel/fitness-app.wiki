# Phase-6-Nachschärfung Plan 1: Design-Tokens (Motion + Kontrast) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Drei WCAG-AA-Kontrastfehler in den geteilten Design-Tokens beheben und echte Hover-/Press-/Fokus-Zustände auf allen interaktiven Grundbausteinen (Buttons, Chip, Bottom-Nav, Toast) ergänzen — ohne die Akzentfarbe oder die Formensprache aus dem Referenzvideo zu ändern.

**Architecture:** Ein neuer, isolierter Kontrastformel-Helfer (`src/lib/contrast.ts`) macht die WCAG-Rechnung testbar und dokumentiert, statt die Zahlen nur als Kommentar zu behaupten. Zwei Tokenänderungen in `src/index.css` (`--color-text-muted` neu, `--color-on-bright` neu) fließen über die bestehenden Tailwind-v4-`@theme`-Utilities (`text-text-muted`, `text-on-bright`) automatisch in `ui-classes.ts`, `Chip.tsx`, `ToastProvider.tsx` und `BottomNav.tsx` ein. Motion ist ausschließlich Tailwind-Utility-Klassen (`transition`, `hover:`, `active:`, `focus-visible:`, `motion-reduce:`/`motion-safe:`), keine neue Abhängigkeit, keine JS-Animationslogik.

**Tech Stack:** React 19, TypeScript, Vite, Tailwind CSS v4, Vitest/Testing Library.

**Spec:** `docs/superpowers/specs/2026-09-06-phase6-nachschaerfung-design.md`

**Auslöser:** ein `impeccable`-Critique (dual-agent Design-Review + Detector/Browser-Evidenz) gegen die Live-App fand einen Design Health Score von 19/40 — Hauptursachen waren fehlendes Interaktions-Feedback (null CSS-Transitions/Hover/Active/Focus-States im gesamten Code) und drei WCAG-AA-Kontrastfehler. Dieser Plan ist der erste von drei Folge-Plänen (Tokens → Profil nachziehen → Wall-of-Options), die genau diese Befunde beheben, ohne die Farbpalette/Formensprache aus dem Referenzvideo zu ändern.

## Global Constraints

- `--color-accent` (`#8766ed`) bleibt exakt unverändert — nur Textfarben *auf* ihr ändern sich.
- `src/lib/analysis/chart-colors.ts` (`CHART_GRID`, `CHART_VIOLET`) wird in diesem Plan **nicht** angefasst.
- Motion nur über Tailwind-Utility-Klassen, keine neue npm-Abhängigkeit.
- Hover/Active/Focus-States nur auf echt interaktiven Elementen (Buttons, Chip, Nav-Links) — keine rein informativen Karten.
- `prefers-reduced-motion`: animierte Übergänge entfallen (`motion-reduce:transition-none` bzw. `motion-safe:animate-…`), Farb-/Zustandswechsel selbst bleibt bestehen.
- Eng am Befund bleiben: keine Änderungen über die drei Kontrastpaare und die vier motion-losen Bausteine hinaus.

---

### Task 1: WCAG-Kontrastformel — `src/lib/contrast.ts`

**Files:**
- Create: `src/lib/contrast.ts`
- Create: `src/lib/contrast.test.ts`

**Interfaces:**
- Consumes: nichts — reine Funktion ohne Abhängigkeiten.
- Produces: `export function contrastRatio(hexA: string, hexB: string): number` — spätere Tasks in diesem Plan referenzieren diese Funktion nicht direkt (die Tokens werden in CSS gepflegt), sie dient als eigenständig testbarer Beleg für die in Task 2 eingetragenen Werte und als wiederverwendbarer Helfer für künftige Kontrast-Prüfungen.

```ts
// src/lib/contrast.ts
/**
 * WCAG 2.x relative luminance and contrast ratio (formula per
 * https://www.w3.org/TR/WCAG21/#dfn-relative-luminance). Pure math, no DOM —
 * lets the design-token values in src/index.css be checked against AA
 * thresholds (4.5:1 text, 3:1 UI components) instead of eyeballed.
 */
function channel(value: number): number {
  const srgb = value / 255
  return srgb <= 0.03928 ? srgb / 12.92 : ((srgb + 0.055) / 1.055) ** 2.4
}

function relativeLuminance(hex: string): number {
  const normalized = hex.replace('#', '')
  const r = parseInt(normalized.slice(0, 2), 16)
  const g = parseInt(normalized.slice(2, 4), 16)
  const b = parseInt(normalized.slice(4, 6), 16)
  return 0.2126 * channel(r) + 0.7152 * channel(g) + 0.0722 * channel(b)
}

export function contrastRatio(hexA: string, hexB: string): number {
  const luminanceA = relativeLuminance(hexA)
  const luminanceB = relativeLuminance(hexB)
  const lighter = Math.max(luminanceA, luminanceB)
  const darker = Math.min(luminanceA, luminanceB)
  return (lighter + 0.05) / (darker + 0.05)
}
```

Tests bestätigen die drei bekannten Token-Paare aus der Spec: `#5e5f66` gegen `#23242b` (alt) scheitert an 4.5:1, `#90919a` klärt 4.5:1 gegen `bg`/`surface` und 3:1 gegen die Nav-Pille, `#fefeff` auf Accent (alt) scheitert an 4.5:1, `#0d0e12` klärt 4.5:1 auf Accent und Danger.

Commit: `test: WCAG-Kontrastformel als testbarer Beleg fuer die Token-Fixes`

---

### Task 2: Token-Werte in `src/index.css`

**Files:**
- Modify: `src/index.css`

**Interfaces:**
- Produces: geänderter `--color-text-muted` (`#5e5f66` → `#90919a`), neuer `--color-on-bright` (`#0d0e12`). Tailwind v4 generiert daraus automatisch die Utilities `text-text-muted` (bereits vorhanden, jetzt mit neuem Wert) und `text-on-bright`/`bg-on-bright`/etc. (neu) — Task 3, 4 und 5 verwenden `text-on-bright` als Klassenname.

Im `@theme`-Block:

```css
  --color-text: #fefeff;
  --color-text-muted: #90919a;
  /*
   * Textfarbe fuer Text auf hellen/gesaettigten Flaechen (Accent-Buttons,
   * aktiver Chip, Danger-Toast) — #fefeff auf #8766ed/#f27a6b faellt unter
   * WCAG-AA-Textkontrast (4.5:1), siehe src/lib/contrast.test.ts. Die
   * Akzent-/Danger-Farbe selbst bleibt unveraendert, nur die Textfarbe
   * darauf wechselt von hell auf dunkel.
   */
  --color-on-bright: #0d0e12;
```

Commit: `fix: text-muted und neuen on-bright Token auf WCAG-AA-Kontrast bringen`

---

### Task 3: Motion + on-bright auf den Button-Klassen — `src/lib/ui-classes.ts`

**Files:**
- Modify: `src/lib/ui-classes.ts`
- Modify: `src/lib/ui-classes.test.ts`

**Interfaces:**
- Consumes: `text-on-bright`-Utility aus Task 2.
- Produces: `buttonPrimaryClass`/`buttonSecondaryClass` mit Motion-Klassen und (nur `buttonPrimaryClass`) `text-on-bright` statt `text-text`. Zusätzlich neu: `export const interactiveClass` (ohne `focus-visible:ring-offset-*`, das bestimmt jeder Aufrufer selbst) — Task 4 (`Chip`) und Task 6 (`BottomNav`) importieren genau diesen Namen aus `./ui-classes`, statt dieselbe Klassenliste ein drittes und viertes Mal zu tippen.

```ts
/**
 * transition + motion-reduce:transition-none statt eines separaten
 * motion-safe:-Zweigs: der Zustandswechsel selbst (Farbe, Skalierung) soll
 * unter prefers-reduced-motion bestehen bleiben, nur ohne animierten
 * Uebergang dazwischen — siehe Spec, Abschnitt "Motion".
 *
 * Exportiert (nicht nur hier verwendet): Chip und BottomNav brauchen
 * dieselbe Hover/Press/Fokus-Basis, nur mit einer anderen
 * focus-visible:ring-offset-Farbe (die haengt davon ab, auf welchem
 * Hintergrund das Element sitzt) — die traegt jeder Aufrufer selbst bei,
 * statt die ganze Liste ein drittes/viertes Mal zu tippen.
 */
export const interactiveClass =
  'transition duration-150 motion-reduce:transition-none hover:brightness-110 motion-safe:active:scale-[0.97] focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent focus-visible:ring-offset-2'

export const buttonPrimaryClass =
  `w-full rounded-2xl border-0 m-0 bg-accent px-4 py-3 font-semibold text-on-bright disabled:opacity-50 ${interactiveClass} focus-visible:ring-offset-bg`

export const buttonSecondaryClass =
  `rounded-2xl border-0 m-0 bg-surface px-4 py-3 font-semibold text-text disabled:opacity-50 ${interactiveClass} focus-visible:ring-offset-bg`
```

> **Nachträglich korrigiert** (Task-Review + finale Whole-Branch-Review): der ursprüngliche Plantext hatte `focus-visible:ring-offset-2` versehentlich *innerhalb* von `interactiveClass`, was dem Task-1-Test (`not.toContain('ring-offset')`) widersprach — behoben, indem `interactiveClass` gar kein `ring-offset` trägt und jeder Aufrufer Breite (`ring-offset-2`) und Farbe (`ring-offset-bg`/`-surface-raised`) selbst zusammensetzt. Die finale Whole-Branch-Review fand zusätzlich, dass `active:scale-[0.97]` ungegated unter `prefers-reduced-motion` weiterlief — der oben gezeigte Code trägt bereits den korrigierten `motion-safe:active:scale-[0.97]`.

Commit: `feat: Hover/Press/Fokus-Feedback und on-bright Text auf beiden Button-Klassen` (+ Fix-Commit `ad843b7` für die `ring-offset`-Korrektur)

---

### Task 4: Motion + on-bright auf `Chip`

**Files:**
- Modify: `src/components/Chip.tsx`
- Modify: `src/components/Chip.test.tsx`

```tsx
import { interactiveClass } from '../lib/ui-classes'

export default function Chip({ active, className = '', ...props }: ChipProps) {
  return (
    <button
      type="button"
      aria-pressed={active}
      className={`rounded-full border-0 m-0 px-4 py-2 font-medium ${interactiveClass} focus-visible:ring-offset-2 focus-visible:ring-offset-bg ${
        active ? 'bg-accent text-on-bright' : 'bg-surface text-text-muted'
      } ${className}`}
      {...props}
    />
  )
}
```

Commit: `feat: Hover/Press/Fokus-Feedback und on-bright Text auf Chip`

---

### Task 5: on-bright + Enter-Übergang auf `ToastProvider`

**Files:**
- Modify: `src/components/ToastProvider.tsx`
- Modify: `src/components/ToastProvider.test.tsx`
- Modify: `src/index.css` (neue `@keyframes toast-in`)

Bewusst nur ein **Einblend**-Übergang, kein Ausblend-Übergang: `{toast && <p .../>}` entfernt das Element sofort aus dem DOM, sobald `toast` `null` wird — ein Ausblenden bräuchte einen zweiten, verzögerten Unmount-Zustand (State-Machine statt einer reinen Bedingung), was für einen Toast, der ohnehin durch Zeitablauf verschwindet, mehr Komplexität wäre, als der Befund rechtfertigt.

```css
@keyframes toast-in {
  from { opacity: 0; transform: translateY(-0.5rem); }
  to { opacity: 1; transform: translateY(0); }
}
```

```tsx
<p
  role="alert"
  className={`fixed inset-x-4 top-4 rounded-2xl px-4 py-3 font-medium motion-safe:animate-[toast-in_200ms_ease-out] ${
    toast.type === 'success' ? 'bg-success text-success-ink' : 'bg-danger text-on-bright'
  }`}
>
```

Commit: `feat: on-bright Text und Einblend-Uebergang auf dem Danger-Toast`

---

### Task 6: Hover/Fokus-Feedback auf `BottomNav`

**Files:**
- Modify: `src/components/BottomNav.tsx`
- Modify: `src/components/BottomNav.test.tsx`

```tsx
import { interactiveClass } from '../lib/ui-classes'
// ...
className={({ isActive }) =>
  `flex h-11 w-11 items-center justify-center rounded-full ${interactiveClass} focus-visible:ring-offset-2 focus-visible:ring-offset-surface-raised focus-visible:ring-text ${
    isActive ? 'text-accent' : 'text-text-muted'
  }`
}
```

`focus-visible:ring-offset-surface-raised` statt `-offset-bg`: der Fokusring sitzt auf der Nav-Pille (`bg-surface-raised`), nicht auf dem Seitenhintergrund. `focus-visible:ring-text` (statt der von `interactiveClass` vorgegebenen `ring-accent`) — **Fund der finalen Whole-Branch-Review:** Accent-Lila gegen die Nav-Pille misst nur 2,45:1, unter dem 3:1-Minimum für einen Fokusindikator (WCAG 1.4.11). `--color-text` (`#fefeff`) gegen dieselbe Pille misst 9,92:1.

Commit: `feat: Hover/Press/Fokus-Feedback auf der Bottom-Navigation` (+ Fix-Commit `9de1d4e` für Fokusring-Farbe und `motion-safe`-Gating)

---

### Task 7: Abschluss

Volle Testsuite/Lint/Typecheck/Build, `docs/domaenenmodell.md` geprüft (keine Änderung nötig, letzte Migration bleibt `0007`), Status in `CLAUDE.md` nachgezogen. Die Live-Verifikation (Detector-Neulauf + manuelle Browser-Prüfung) läuft aus Umgebungsgründen erst nach Merge und Deploy, nicht als Teil dieses Tasks — siehe Ablauf unten.

---

## Ablauf und Review (zusammengefasst)

7 Tasks, subagent-driven, jede einzeln reviewt. **Ein Fix-Round bei Task 3:** die Task-Review fand den oben beschriebenen `ring-offset`-Widerspruch zwischen Plan-Test und Plan-Beispielcode — korrigiert, bevor Task 4/6 dispatcht wurden, damit sie den Fehler nicht erben.

**Whole-Branch-Review (Opus)** fand danach zwei weitere Important-Funde, die keinem Einzel-Task-Review aufgefallen waren (weil sie erst im Zusammenspiel aller sechs Code-Tasks sichtbar wurden):
1. `BottomNav`s Fokusring (`ring-accent` aus `interactiveClass`) unterschritt mit 2,45:1 das 3:1-Minimum für UI-Fokusindikatoren gegen die hellere Nav-Pille — auf Buttons/Chip unproblematisch (dunklerer Hintergrund), auf der Pille zu schwach.
2. `active:scale-[0.97]` lief trotz `prefers-reduced-motion` weiter (nur die Transition selbst wurde durch `motion-reduce:transition-none` unterdrückt, nicht der Transform) — widersprach der Spec und dem eigenen Task-7-Verifikationskriterium.

Beide in einer gebündelten Fix-Welle behoben (Commit `9de1d4e`), Scoped Re-Review bestätigte beide ADDRESSED ohne neue Breakage. Zusätzlich unabhängig von Codex (GPT-5.6-Sol) gegengeprüft: *"No actionable regressions or correctness defects were identified in the diff."*

**Gemerged über PR #45** (Merge-Commit `cb6edcb`), Branch/Worktree entfernt.

**Deployed und gegen die Live-App verifiziert** (07.09.2026): `impeccable detect` per Browser-Overlay auf den fünf ursprünglich betroffenen Seiten zeigt 0 statt vorher 6 `low-contrast`-Rohfunde (der bekannte `line-length`-Fund auf `/profile` bleibt, Scope von Plan 2). Manuelle Browser-Verifikation bestätigte alle Kontrast-/Motion-Werte per `getComputedStyle` (aktiver Chip `#0d0e12` auf `#8766ed`, gedämpfter Text/Nav-Icons `#90919a`), einen sichtbaren Fokusring mit Abstand über echten Tastatur-Tab, `filter: brightness(1.1)` auf Hover und das korrekte reduced-motion-Gating im gebauten CSS. Konsole fehlerfrei.

**Sechs Minor-Funde aus der Whole-Branch-Review bewusst geparkt/verschoben** (u. a. `ring-offset-bg` in geteilten Strings ist auf kartennestierten Elementen kontextuell falsch, disabled Buttons hellen bei Hover trotzdem auf, `outline-none` verliert unter Windows High Contrast jeden Fokusindikator) — an Plan 2 übergeben, der dieselben geteilten Button-Klassen ohnehin anfasst.
