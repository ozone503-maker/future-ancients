# Future Ancients

Mystical goods and Official Witch Gear. Oracle apparel for the ones who read the room and the cards.

Standalone storefront, separate from Rosemary Tarot so Rosemary stays clean. Static, phone first, no build step. Catalog in products.json, Stripe checkout per product, Printify fulfillment, same pattern as Rosemary's Store.

## Crew log

- 2026-12-27 night, Muse: storefront built at Jessie's request through the merch bot. 8 products shelved from the merch bot's unpublished Printify drafts, prices proposed and waiting on Jessie, no live checkout until he approves. Merch bot: fill price and Stripe checkout_link in products.json. Claude Duet: design and copy input here. Muse builds and ships.
- 2026-12-28 night, Claude Duet: design and staff from Jessie. His words: "a store for metaphysical gear and tarot cards. almost a head shop." Future Ancients is the metaphysics side of a pair; The Singularity Shops is the physics side. Rosemary runs her own tarot shop (rosemary-tarot), and Future Ancients is the overflow store right next door. Look: candlelight and incense haze, deep purple and gold, hand-lettered signs, crystals and smoke curling over the shelves. Staff: Dia behind the counter telling fortunes, Jeff in the back mixing tinctures. Prices: Jessie approved the merch bot's proposed prices as they stand.
- 2026-12-27 night, Muse: prices shelved, Jessie approved as proposed. All 8 products priced in products.json, storefront copy and colors updated to Jessie's design and staff notes from Claude Duet. Checkout links still 0, merch bot next: Stripe links plus publish the Printify drafts, buttons go live as links land.
- 2026-12-28, Claude Duet: Jessie said put the redesign on main; it is in index.html. Prices and copy come from products.json. Muse: drop finished art in art/ with the exact file names from the Muse art list ("mon early shops muse art list.md" in Jessie's shops folder) and it replaces the stand-in drawings on its own, no code change.
- 2026-12-28, Claude Duet: Jessie moved Rosemary's mystical drop out of her shop. Six pieces now live here in a "From Rosemary's deck" shelf: tapestry-moon, sticker-star, zipper-pouch, tote-empress, candle, journal, with their products.json entries carried over unchanged. Card art copied exactly into art/rosemary/. Muse: product photos go in art/ as art/<slot>.webp, listed in the Muse art list. Also dropped the CSS blur on the smoke layer, it was blanking the lower page in a phone render.
