# Atelier 0.3.1-beta-en · Validation

Target: WoW Forever 1.60.1.71542, manifest interface 16001. Author: Chamalla.

| Check | Result |
| --- | --- |
| All eleven runtime modules loaded and executed under Lua 5.1.5 | Passed |
| Original 0.3.1 functional suite with English display expectations | 290 assertions passed |
| English edition, currency labels, observation ages and tab labels | 8 additional assertions passed |
| Total Lua assertions | 298 passed |
| Build-detection utility | 3 Python tests passed |
| Runtime code-structure comparison against the exact French 0.3.1 archive | Passed: only string payloads changed; numeric constants, operators, control flow and API calls retained |
| Language scan of runtime strings | No untranslated accented interface strings; the accent-folding table is intentionally retained for item-name sorting |

The reference French ZIP has SHA-256 `4c643c8438e378ddfc4cc5f124c2ad2828059470abe841eb158ee7433f445e66`. Its bytes and the French source folder were not replaced by this edition.

The retained functional checks cover AH depth, limited and unlimited vendor stock, mixed sourcing, manual zeroes and overrides, missing or old prices, auction commission, minimum yields, learned intermediate recipes, shared supply and surplus, scans and timeouts, mailbox invoices, history costs and periods, all three themes, sorting and native-tooltip delegation.

Material-tooltip checks include the actual material ID, native-link fallback, selected plan cost versus observed prices, per-unit and bundle prices, stale and partial observations, manual vendor declarations, crafted intermediates, already-paid surplus, refresh without repeated lines, reused cards and hiding on closure. Fictional demo IDs are never sent to the native item setter.

Game APIs and widgets are simulated. The English text layout and real tooltips still require in-game validation, as do market responses and interactions with other add-ons. These checks do not claim a live AH scan or a real sale was executed for the English build. The older French HTML sketch is not included in this edition.

## In-game checks

1. Install only the English `Atelier` folder. Enter `/atelier diag`; confirm `0.3.1-beta-en` and the recipe/AH APIs.
2. Open each profession, sync and inspect learned recipes. Names follow the game client's language.
3. Visit a supplies vendor and compare purchase price, bundle size and stock with a material tooltip. Distinguish vendor purchase cost from the native vendor resale line.
4. Run a full AH scan. Compare a material and a crafted product with actual listings. Use **Check at AH** and **Refresh my prices** and inspect source ages.
5. Hover material cards, names, icons and price buttons, including an uncached item. Refresh prices while hovering and change recipes; no previous item or duplicated price block should remain.
6. Compare intermediate buy and auto modes, including a cloth → bolt → bag plan and reused surplus.
7. Enter manual purchase and sale prices with a decimal point and comma. Check intentional zero, missing price and declared vendor labels. Restore **Automatic**.
8. Check all three themes, long item names, column alignment, English labels and both sort directions.
9. Read an accessible AH seller receipt. Compare quantity, commission, refunded deposit and net proceeds; repeat the import to check duplicate handling. Test declared, estimated and unknown costs.
10. Use period presets, item search and a custom **DD/MM/YYYY** range. Add a manual sale. Reload and verify stored settings, recipes, prices and history.
11. Enter and leave `/atelier demo`; confirm English fictional data stays separate. Close Atelier and check that native tooltips disappear.
12. If switching from the French build, replace the same add-on folder and retain saved data. Confirm historical numeric data and settings remain available. Native item and profession names remain client-localized.

For a failure, retain the exact Lua error, `/atelier diag` output and the step performed.
