# Audit-P0-Fix (PR #77)

Behebt die beiden P0-Funde aus dem Mobile-Audit vom 13.10.2026 (16/40 Design, 13/20 technisch). Gemerged (`fd8be3d`), deployed und live verifiziert.

## 1. Training ohne Profilgewicht abschließbar

Vorher war „Training abschließen“ ohne Körpergewicht im Profil deaktiviert — das erste Training eines neuen Kontos ließ sich nicht beenden.

Jetzt schließt das Training trotzdem ab. Der Verbrauch wird dann nicht berechnet: `workout_sessions.gesamt_kalorien` bleibt `null`, statt eine Zahl zu erfinden. Der Abschluss-Screen blendet die kcal-Kachel in dem Fall aus. Unter „Körpergewicht für die kcal-Berechnung“ steht ein Link „Gewicht im Profil eintragen“.

## 2. Dezimalkomma im Satz-Formular

Vorher wurde „22,5“ kg über `Number()` zu `NaN` und still als leeres Gewicht gespeichert.

Jetzt liest `parseDecimal` (`src/lib/parse-decimal.ts`) Komma und Punkt. Leeres Feld bleibt leer, unlesbare Werte, negative oder gebrochene Wiederholungen werden mit einem Hinweis am Feld abgelehnt, die Eingaben bleiben stehen. Die Felder öffnen auf dem Handy die Zifferntastatur.

Die übrigen Zahlenfelder (Ernährung, Körper, Profil) sind native Zahlenfelder und waren nicht betroffen.

## Einordnung

Die restlichen Audit-Funde sind in vier Blöcke aufgeteilt, je mit eigener Spec und eigenem Plan: (1) einheitliches Designsystem, (2) Hero-Bereiche und kompakte Listen inkl. Home, (3) ehrliche Daten und Logik, (4) Performance, PWA, Security.
