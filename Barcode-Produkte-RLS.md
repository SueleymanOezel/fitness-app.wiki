# Barcode-Produkte: RLS-Fix

**Direkt auf `master` (Commits `86003fc`, `6ce1b30`), Migration `0012`, gegen Produktion verifiziert — Stand 22.09.2026.**

**Problem:** Bei per Barcode gecachten Produkten markiert `created_by` nur die Person, die den Barcode zuerst gescannt hat — nicht echte Autorenschaft. Die Policy `products_update_own` erlaubte dieser Person trotzdem, das geteilte Produkt in place zu ändern (und hatte kein `with check`); `products_delete_own` hatte dieselbe Schwäche beim Löschen.

**Design (vom Nutzer bestätigt):** Ein Produkt **mit Barcode** wird von niemandem mehr direkt geändert oder gelöscht — jede Korrektur legt eine eigene Kopie ohne Barcode an. Nur ein Produkt **ohne Barcode** (rein persönlich, z. B. „Eigenes Produkt" ohne Scan) bleibt für die erstellende Person direkt bearbeitbar.

**Umgesetzt (TDD):**
- Migration `0012_products_barcode_own_policies.sql`: `products_update_own` (jetzt mit `with check`) und `products_delete_own` auf `created_by = auth.uid() and barcode is null`.
- `src/lib/product-edit.ts`: `saveProductEdit` nimmt den Update-Pfad nur noch bei eigener Zeile **und** `barcode === null`, sonst Kopie.
- [Domain Model](Domain-Model) entsprechend aktualisiert.

**Verifikation:** 990/990 Tests grün (inkl. Regressionstest „kopiert statt überschreibt, wenn das Produkt einen Barcode hat, selbst wenn es dem Nutzer gehört"); per Supabase-MCP gegen Produktion geprüft, dass beide Policies `barcode is null` tragen.
