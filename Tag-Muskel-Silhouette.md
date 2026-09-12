# Tag-Muskel-Silhouette

**Gemerged, deployed, live verifiziert — PR #63, Stand 11.09.2026.**

Dritter und letzter Teil des Übungsauswahl-Folgewunsches (siehe [Plan-Erstellungs-Assistent](Plan-Erstellungs-Assistent)). Bounded-Task (kein Spec/Plan-Dokument, `superpowers:brainstorming`-Bounded-Pfad, danach `superpowers:test-driven-development`). Zwei bewusste Scope-Entscheidungen im Brainstorming: **vereinfachtes Diagramm statt anatomisch präziser Illustration** (17 rohe `muskelgruppen_primaer`/`sekundaer`-Werte → 10 gruppierte Zonen, `src/lib/muscle-zones.ts`), und **„Importieren" komplett weggelassen** (existiert nirgends in der App, eigenes künftiges Vorhaben).

**Umgesetzt:** neue reine Funktion `zonenFuerTag` (zwei Pässe, primäre Treffer gewinnen immer gegen sekundäre, unabhängig von der Übungsreihenfolge im Tag) + neue Komponente `TagMuskelSilhouette` (zwei kleine Inline-SVGs, Vorne/Hinten nebeneinander, grobe Rechteck-Formen statt anatomischer Pfade), eingebaut in die bestehende `DayBlock`-Ansicht in `TrainingPlanEditPage.tsx`. Muskeldaten kommen aus dem bereits geladenen `useExercises`-Katalog — keine neue Query. Farben: volles Akzent-Lila für primär, gedämpft (40 % Opacity) für sekundär, Grau für untrainiert.

**Code-Review fand keine Critical/Important-Funde.** Ein interessanter Nebenbefund (kein Handlungsbedarf für diesen PR): `var(--color-accent-text)` funktioniert in SVG-`fill`/`fill-opacity` auf einem `<g>`-Element tatsächlich problemlos — entgegen einer bisherigen Annahme im Code, die `VitaIcon.tsx` und `chart-colors.ts` dazu gebracht hat, stattdessen Hex-Literale zu hartcodieren.

**Stand: 919/919 Tests grün**, Lint sauber, `tsc -b --noEmit` sauber, `npm run build` erfolgreich. Keine Migration.

**Live-Verifikation im echten Chrome-Tab gegen Produktion:** Wegwerf-Testplan angelegt, „Bankdrücken an der Maschine" (Brust) hinzugefügt — Vorderansicht zeigt die Brust-Zone korrekt lila, alle anderen neun Zonen bleiben grau. Testplan danach wieder gelöscht, Produktionsdaten unverändert. Konsole ohne Fehler.

**Damit sind alle drei Teile des ursprünglichen Übungsauswahl-Folgewunsches abgeschlossen** (Pfund→kg, Plan-Erstellungs-Assistent, Tag-Muskel-Silhouette).

Nächster Schritt danach: Wettbewerbsanalyse — siehe [Aktive-Satz-Anzeige](Aktive-Satz-Anzeige) für den ersten priorisierten Punkt.
