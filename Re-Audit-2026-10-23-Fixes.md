# Fixes aus dem Re-Audit (23.10.2026)

Aus dem 26/40-Snapshot (`.impeccable/critique/2026-10-18T23-32-05Z__vitaloop-web-app.md`) abgeleitete Funde, je ein PR, alle gemerged, deployed und live verifiziert (Live-Bundle `index-DisErC5I.js`). Keine Migration, das Domänenmodell ist unverändert.

## Live-Session (PR #102)
- Pausen-Timer, „Pause vorbei“ und „Satz abschließen“ bilden **eine feste Leiste am unteren Rand** (Daumenzone). Der Satz-Button schwebt nicht mehr über den RIR-Chips (Regression aus der Gym-Szene). Der Button liegt in der Leiste und gehört per `form`-Attribut zum Satz-Formular.
- „Letztes Mal: 70 kg × 8 · RIR 1“ steht bei **jedem** Satz unter „Satz N von M“, nicht nur vor dem ersten.

## Home (PR #103, #105)
- Die Link-Liste (Ernährung/Training/Körper/Analyse, doppelte die beschriftete Navigation) ist durch die Karte „Diese Woche: 2 Trainings · −0,7 kg · Ø 913 kcal“ ersetzt, verlinkt auf die Analyse. Teile ohne Daten entfallen; der Kalorienschnitt zählt den unfertigen heutigen Tag nur mit, wenn er der einzige ist.
- Kalorienkarte mit Aufklapper „So entsteht dein Ziel“ (Home und Ernährung): Tagesbedarf, Abnehmen/Zunehmen, Ziel. Das heutige Training wird angezeigt, aber nicht aufs Ziel addiert (der Aktivitätsfaktor enthält es schon). Bei manuell gesetztem Ziel entfällt die Rechnung.

## Navigation und Hierarchie (PR #106)
- Zurück-Pfeil im Header aller Unterseiten; die Text-Links am Seitenende entfallen. Die Zuordnung steht in `parentRoute()`.
- Plan-Editor: eine Primäraktion pro Screen, Verschieben als ↑/↓. „Löschen“ in „Meine Pläne“ ist ein ruhiger Text-Button, der Bestätigungsdialog bleibt rot.

## Analyse (PR #107)
- „Dashboard anpassen“ / „Fertig“; die Häkchen erscheinen nur in diesem Modus.
- Leere Graphen mit kleinem gedämpftem Titel; Einheiten in Titeln („Kraftverlauf (geschätztes 1RM)“, „Volumen je Übung (kg)“).

## Kleinigkeiten (PR #108)
„Heute bearbeiten“ im Körperbereich, kcal-Vorschau im Mengen-Schritt, Produktname als Titel im Bearbeiten-Dialog, Toast „Gespeichert.“ im Plan-Editor, Dauer nie negativ, Checkboxen 24 px, Login-Wechsel als Link.

## Bewusst offen
Zwei Spalten ab 1024 px (mobile-first), RIR-Chips als `radiogroup` (abwählbar, daher Toggle-Buttons), zu einer Karte gebündelte leere Graphen, kontrastschwaches deaktiviertes „Weiter“, Historie mit mehr Infos, verschachtelte Scrollbereiche im Eintrags-Sheet. Ein erneutes Re-Audit steht aus.

## Zweiter Durchgang nach dem Re-Audit 23.10. (26/40)

- **Session (#109):** RIR-Reihe bleibt über der Pausen-Leiste, Häkchen statt Play, „Übung entfernen“ in der offenen Karte.
- **Eintrags-Sheet (#110):** Suche zuerst und fokussiert, Scannen/Manuell in einer Reihe, Barcode-Nummer eingeklappt, Mengenfeld fokussiert mit Schnellmengen („wie zuletzt 80 g“, 50/100/200 g).
- **Look (#111):** Schrift Barlow (Text) und Barlow Semi Condensed (Titel, Kennzahlen, Timer), selbst gehostet; Graphfarbe je Bereich (Training Mint, Ernährung Orange, Körper Lila).
- **Analyse (#112):** „Kurz gesagt“ mit drei Aussagen, eine Übungsauswahl, drei Hauptgraphen + „Mehr Graphen“, kompakte Checkliste beim Anpassen, Einheiten und ganzzahlige kg-Achsen.
- **Konsistenz und Screenreader (#113):** Primär-Button nach Bedeutung, Profil mit Zurück-Pfeil, eindeutige Namen für Häkchen/Löschen/Verschieben, Karten-Labels als Überschriften.
- **Kleinigkeiten (#114):** erste Woche ohne „—“ auf Home, Login mit Nutzensatz, Passwortregel und Feldfehlern, Makros = 100 %, Historie ohne Doppelnamen, Leerzustände nennen, was fehlt.

Offen: „Kurz gesagt“ auch für Ernährung/Körper, verschachtelte Scrollbereiche im Eintrags-Sheet. Nächster Schritt: Re-Audit.
