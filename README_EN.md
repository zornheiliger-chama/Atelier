# Atelier · Craft & Profit [EN]

**By Chamalla · English edition · version 0.3.1 beta · WoW Forever 1.60.1 / interface 16001**

| Language | Add-on download | Release notes |
| --- | --- | --- |
| English (EN) | [Atelier_v0.3.1_EN.zip](https://github.com/zornheiliger-chama/Atelier/releases/download/v0.3.1-beta-en/Atelier_v0.3.1_EN.zip) | [English release](https://github.com/zornheiliger-chama/Atelier/releases/tag/v0.3.1-beta-en) |
| Français (FR) | [Atelier_v0.3.1.zip](https://github.com/zornheiliger-chama/Atelier/releases/download/v0.3.1-beta/Atelier_v0.3.1.zip) | [Version française](https://github.com/zornheiliger-chama/Atelier/releases/tag/v0.3.1-beta) |

This edition has the same crafting, pricing, intermediate-material, sales-history, sorting and theme features as the French 0.3.1 release. Its own interface, messages, demo and price tooltips are in English. Item and profession names, and the native part of item tooltips, follow the language of your game client.

## Install or switch language

1. Download the **Atelier ZIP for your preferred language** using the table above. Use the named Atelier file rather than GitHub's automatically generated source archive.
2. Extract the archive. Copy only its `Atelier` folder into your game's `_forever_/Interface/AddOns/` folder. On the inspected macOS installation this is `/Applications/World of Warcraft/_forever_/Interface/AddOns/`.
3. Check that the final path is `.../AddOns/Atelier/Atelier.toc`, without an extra enclosing folder.
4. For an update or language switch, replace the existing `Atelier` folder. **Install one language edition at a time.** Both editions use the same add-on folder and `AtelierDB` saved-data format. There is no need to delete saved data to switch languages.
5. Restart the game for a first installation, or enter `/reload` when replacing an already installed copy. Enable Atelier in the add-on list if necessary, then enter `/atelier`.

The interface identifies this edition as `0.3.1-beta-en`. This is a beta: automated checks passed, but the English text layout and new material tooltips still need validation in the game client.

## First use

1. Open each profession on the current character. Atelier stores only that character's learned recipes. Linked professions, guild professions and unlearned recipes are excluded.
2. Visit a supplies vendor. Atelier records the character's observed **purchase prices per unit**, including applicable discounts, and the observed stock. It also retains the bundle size and bundle price for price checks. It does not substitute an item's vendor resale value for its purchase cost.
3. Open the Auction House and click **SCAN ENTIRE AH**. Keep the AH open and avoid concurrent searches or scans from other add-ons.
4. Adjust **Crafts per batch**, the estimated **Cut %**, minimum return on cost, minimum profit and maximum budget. A maximum budget of zero means unlimited. The sale-price range also uses gold; a maximum sale price of zero means unlimited.
5. Select a recipe to inspect its materials and estimated batch result. Hover a crafted item or material to view its native tooltip.
6. Use **Check at AH** to refresh the selected recipe's product and materials before buying. **Refresh my prices** checks the products and materials of all synced professions. When intermediate crafting is enabled, targeted searches also include its known raw materials.

These are estimated opportunities if an item sells. An AH listing price or competing quantity does not prove demand or guarantee a sale.

## Material tooltips and manual prices

Hover a material's card, icon, name or price button in the right-hand panel. The tooltip shows the native item properties followed by **ATELIER · PURCHASE PRICES**:

- The quantity required for the batch, its selected total cost and its average cost per required unit.
- The chosen method: AH, vendor, a mixture, a manual quote, crafting or previously paid batch surplus.
- The first price tiers actually used when a purchase spans multiple prices or sources. Additional tiers are included in the total cost.
- Separately, the lowest observed AH price and the character's recorded vendor purchase price, with the bundle size and bundle price when available.
- The age of each source, old or partial AH observations and observed vendor stock. A missing price remains unknown.

Hovering does not trigger an AH search. **Check at AH** refreshes AH quotes; visiting the relevant vendor refreshes that vendor's purchase price and stock. The minimum AH price only applies to the cheapest observed tier and may not cover the required quantity. The selected cost uses the actual plan's remaining supply.

The native game tooltip may also show an item's **vendor sell price**. That is different from the **Vendor purchase** price shown by Atelier. Vendor unit prices are calculated from the observed bundle price divided by its item count.

For a crafted intermediate, Atelier retains the cost of its raw materials. Its direct AH price is shown as a separate observation. Batch surplus is identified as already produced and paid for in the current plan; it is not treated as a free, newly purchased material. **Plan & shopping** provides the raw materials and crafting steps.

Amounts in the material tooltip retain copper precision above one gold. A `~` prefix indicates a unit or average value rounded to copper. Table amounts above one gold retain the original compact gold/silver display.

Click a price amount to edit the **direct purchase** quote, in gold per unit. Both a decimal point and a decimal comma are accepted, to copper precision: `0.1250` or `0,1250` means 12 silver 50 copper. Zero must be entered intentionally. A manual quote takes priority for direct purchase, while the plan may still prefer crafting a cheaper intermediate. A declared vendor quote is explicitly labelled **Manual vendor price (declared)**; it is distinct from a recorded vendor observation.

**Automatic** removes only the override for the selected purchase or sale quote. Scans do not overwrite manual corrections. Opening an existing declared vendor price preserves its vendor setting.

## Intermediate crafting and shopping plans

**Intermediates: auto** compares buying the required quantity of a material with crafting it using recipes learned by either synced profession. **Intermediates: buy** disables that expansion for comparison.

Plans can contain several dependency levels, such as cloth → bolt → bag. They use the minimum recipe yield, round up to whole crafts and reuse surplus within the same batch. The cost of the full production batch is paid; speculative resale of leftovers is not deducted. Vendor, AH and manual quotes all participate in the comparison.

Market quantities are shared across branches of one plan, preventing the same cheap units from being counted multiple times. Limited cheap vendor stock can supplement AH tiers. **Plan & shopping** lists total purchases, intermediate crafting steps in dependency order, the final craft and remaining surplus.

This is a bounded local comparison, not a global optimization of every possible buy/craft mixture. Each material's remaining requirement is compared as a complete purchase or complete manufacture. Equal-cost routes retain purchase. The search stops at ten dependency levels or 500 nodes per recipe and reports a reached limit; conversion cycles are interrupted.

## Profit calculations

Atelier calculates the economic cost of the whole batch, including materials already owned. Inventory is not assumed to be free. It uses the recipe's minimum produced quantity, multiplied by the number of crafts.

Estimated net proceeds are the expected sale amount less the editable auction cut, initially 5%. Profit is net proceeds minus batch cost. Return on cost is `(profit / cost) × 100`. The break-even sale price per unit accounts for the estimated commission.

The deposit is not deducted in a successful-sale simulation that refunds it. Expirations, cancellations, relisting losses and special taxes are not modelled. Prices older than 30 minutes and partial or missing observations are identified and are not promoted as opportunities. Missing supply or an absent listing does not become a zero price.

## Sales & profit

The **Sales & profit** tab saves records for the current character. Filter by **7 d**, **30 d**, **90 d**, **All**, an item search or a custom inclusive date range. **Dates remain DD/MM/YYYY in the English edition**, preserving the same behavior as the French release.

Open the mailbox and click **Read sale mail**. Atelier also checks accessible mail when it opens or changes. Only completed AH seller invoices are imported. Purchases, pending sales, personal mail and refunds are excluded. Atelier never collects, sends or deletes mail, money or items.

Net proceeds equal the invoice money **minus the refunded deposit**. The AH commission has already been deducted and is not subtracted again. The record represents a completed sale even if its mail has not yet been collected.

| Cost basis | Treatment |
| --- | --- |
| Estimated cost | Uses available learned recipes and recent prices when the sale is recorded. It is then frozen; it does not prove the actual historical purchase cost. |
| Declared cost | The total cost entered by the user with **Cost…**. |
| Unknown cost | The sale remains in net-sales totals, but its profit is excluded from profit totals. |

**Cost…** can save a declared total, estimate it using currently known prices, or restore unknown cost. Later market-price updates do not retroactively change recorded costs. Profit on declared costs and estimated profit are summarized separately.

**+ Sale** records a manual operation: date, item ID or name, quantity, total net proceeds and optional total cost. Enter net proceeds after commission and excluding any deposit refund.

Only invoices still accessible in the mailbox can be recovered. The API does not provide an exact sale timestamp here. Automatic dates prefixed with `~` estimate mail arrival from expiry; otherwise first observation is used. Entered dates are declarative.

Repeated reads attempt to avoid duplicates and distinguish identical invoices present together. The client supplies no unique invoice ID in this API, so rapid collection, identical receipts and partial mailbox lists can remain ambiguous. Verify imported totals. Buyer names, private sender names and message bodies are not saved.

## Appearance and sorting

The top-right theme menu retains **Atelier Look**, **Horde** and **Alliance**. The initial faction appearance follows the character; subsequent choices are saved. The theme applies immediately to crafts, history and open input windows. It uses textures, crests and fonts supplied by the game client.

Click any data-column header to sort, then click again to reverse the direction. An arrow marks the active column and order. Text columns initially sort alphabetically and numeric columns initially sort descending. Crafts and sales retain separate choices. Unknown values stay at the bottom in both directions. Sorting does not change totals or filters.

## Commands

| Command | Action |
| --- | --- |
| `/atelier` or `/atl` | Open Atelier. |
| `/atelier demo` | Enter or leave the isolated fictional demonstration. |
| `/atelier scan` | Request a full scan while the AH is open. |
| `/atelier sync` | Read the currently open profession. |
| `/atelier diag` | Show add-on version, client build, interface and API availability. |
| `/atelier sales` | Open sales history. The existing `/atelier ventes` alias also remains supported. |

Demo recipes, items, prices and sales are fictional and separate from real data. Demo tooltips never send synthetic item IDs to the native item tooltip API. There is no demo button. Filters are shared with normal use.

## Compatibility and limitations

The target inspected for this release is Forever 1.60.1.71542, interface 16001. The English edition changes text and language metadata, while preserving the original calculation and scan code structure.

Atelier detects available functions rather than rejecting a particular build number. Learned recipes come directly from the game client, so no manually maintained Wowhead catalog is required. WoW still requires an `Interface` field in the manifest, and an add-on cannot rewrite its own files from within the game. The included `tools/update_interface.py` detects an installed Forever build and proposes that metadata:

```sh
python3 tools/update_interface.py
python3 tools/update_interface.py --write
```

On Windows, pass the path to `.build.info` with `--build-info`. Changing manifest metadata is not a substitute for checking APIs after a game update.

- A full scan uses `C_AuctionHouse.ReplicateItems` and a local 15-minute cooldown, including other add-ons' requests detected after Atelier loads. The server may apply additional limits. Failed requests retain previous prices.
- The replicate API does not expose an atomic completion marker here. Atelier waits for the listing count to stabilize, then reads in batches to limit UI freezing. Changing or invalid data is retried or marked partial.
- Targeted searches respect AH availability and wait for complete responses. Some non-stackable variants may need additional client item-key information. Other add-ons' searches can interrupt a refresh.
- The 100 cheapest recorded tiers per item are retained. Requirements beyond recorded depth are insufficient; prices are not extrapolated.
- Recipe calculations compare item IDs. Detected multiple qualities, optional compositions, currency requirements, recrafting and salvage recipes are excluded or unsupported. Unidentified equipment variants require manual verification.
- Random profession bonuses, recovered materials, cooldowns and daily limits are not modelled. Minimum yield is used. A batch is an economic simulation, not a promise that the character can craft it immediately.
- Vendor quotes reflect the last observed visit and the character's discounts. Offers requiring additional items or currency are not treated as gold-only prices. Observed stock can change before a purchase.
- Atelier does not automatically buy or craft. Always verify the actual item variant, quantity and market before committing in game.

## Validation and support

Run the included suite from the extracted project root with Lua 5.1:

```sh
lua tests/run.lua
```

The English edition passes the same 290 functional assertions as the French 0.3.1 release, plus English-interface checks recorded in `VALIDATION.md`. APIs and widgets are simulated. The English layout, native tooltip appearance, real market responses and interactions with other add-ons still need in-game checks.

This package does not include a translated version of the older 0.3.0 HTML sketch. It is not required by the add-on. Existing repository screenshots show the French 0.3.0 interface and are retained as design references.

For a Lua error, retain the exact message, `/atelier diag` output and the action that triggered it. No third-party library is bundled. Item icons and native tooltip properties are provided by the WoW client.
