# Fokus je Muskelgruppe (T9)

**Gemerged, deployed, live verifiziert — PR #67, Merge-Commit `186581b`, Stand 22.09.2026.**

Letzter Punkt der Wettbewerbsanalyse-Liste (Punkt 4 „Fokus/Vernachlässigung je Muskelgruppe über die Trainingshistorie"). Die bestehende [Tag-Muskel-Silhouette](Tag-Muskel-Silhouette) zeigte bisher nur den gerade bearbeiteten Trainingstag, nicht die Historie. Bounded-Task (kein eigenes Spec/Plan-Dokument).

**Nutzer-Entscheidungen:** Silhouette mit Farbverlauf statt eines weiteren Balkendiagramms (T6 „Volumen je Muskelgruppe" deckt Volumen schon ab); Kennzahl ist die **Trainingshäufigkeit** (Anzahl unterschiedlicher Sessions je Zone), nicht Volumen oder Satzanzahl; nur primäre Muskeltreffer zählen; Zonen mit 0 Treffern bleiben neutral grau.

**Umgesetzt:**
- Reine Funktion `haeufigkeitJeZone` in `src/lib/muscle-zones.ts` (zählt je Zone unterschiedliche `workout_session_id`s, Aufwärmsätze ausgeschlossen).
- Die Körpergeometrie wurde in die geteilte Komponente `src/components/MuskelSilhouetteFigur.tsx` extrahiert, parametrisiert über eine Farbfunktion je Zone; `TagMuskelSilhouette` ist jetzt ein dünner Wrapper mit unverändertem Verhalten.
- Neuer Graph `src/components/charts/MuscleFocusChart.tsx`, registriert als **T9** in der Analyse-Registry, reines SVG (kein Recharts), keine neue Abfrage. Deckkraft 15–100 % relativ zur meisttrainierten Zone im gewählten Zeitraum.

**Verifikation:** 986/986 Tests, Lint, Typecheck, Build grün. Live mit einem Wegwerf-Plan geprüft: nach einem Satz „Bankdrücken an der Maschine" ist die Brust-Zone voll lila, alle anderen neun Zonen grau. Kein Schema-Wechsel.
