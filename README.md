# Shadowchef (working title) 👨‍🍳

A kitchen app built by a working chef, for chefs, cafe owners, caterers and private chefs.

## The problem
Most kitchens still run food cost and prep on Excel or paper.
After a hard service, nobody has the energy to learn a complicated app.
Shadowchef aims to be usable without a manual, but deep enough for a real kitchen.

## What it does
- **Capture:** photograph or paste a recipe, supplier invoice or menu. AI reads it, the chef approves it.
- **Price book:** supplier prices come straight from invoices, kept to sub-cent accuracy. A missing price shows as "No price", never $0.
- **Recipes as components:** sauces, doughs and garnishes are saved once and reused across dishes, so one change updates every plate that uses it.
- **Costing:** live cost per plate and per batch, and food cost % against the selling price.
- **Menu:** paste a whole menu, link each dish to its recipe, see what every plate really costs.
- **Mise:** scale recipes to covers and turn them into prep and order lists.
- **Print and service view:** clean recipe cards for the pass.

## One recipe format for chefs, AI and robots
Recipes are stored in a structured format designed to be easy for humans to read,
for AI to reason about, and for future kitchen automation to follow.

## Screenshots
(sample data only)
<img src="chef1.jpg" width="250"> <img src="chef2.jpg" width="250"> <img src="chef3.jpg" width="250">

## Status
In active development, private preview. Solo founder.

## How it's built
I'm a chef, not a programmer. I design the product from the kitchen side and build it with AI agents.
Development happens almost every day in a private repository on Grok Build Origin (formerly Cursor); this page is the public showcase.

## Next
- Imported recipes split automatically into dish and components, with full version history
- Alerts when an ingredient price rise pushes a dish over its food cost target
- Public beta

## Build log

Built alongside kitchen shifts with AI coding agents (Grok Build cloud agents) and Google Gemini for reading uploads. The source code is private; this is a summary of what has landed, updated as work continues.

### Commits by week

| Week | Commits |
| --- | ---: |
| 31 Aug – 6 Sep 2026 | 10 |
| 7 Sep – 27 Sep 2026 | 0 |
| 28 Sep – 4 Oct 2026 | 1 |
| 5 Oct – 11 Oct 2026 | 0 |
| 12 Oct – 18 Oct 2026 | 208 |
| 19 Oct – 25 Oct 2026 | 48 |
| 26 Oct – 1 Nov 2026 | 47 |
| 2 Nov – 8 Nov 2026 | 44 |
| 9 Nov – 15 Nov 2026 | 56 |
| 16 Nov – 22 Nov 2026 | 45 |
| 23 Nov – 29 Nov 2026 | 51 |
| 30 Nov – 6 Dec 2026 | 48 |
| **Total (to 6 Dec)** | **558** |

### What landed

- **31 Aug – 6 Sep:** first commit; capture-first dish screen with plate cost and 50-cover mise; invoice reading; price book with pack vs piece display.
- **28 Sep – 4 Oct:** invoice photos are no longer kept after they are read.
- **12 Oct – 18 Oct:** the biggest week: capture from text, photos, and PDFs; AI usage metering; organising recipes for review; plate costing; phone Capture, Inbox, and result card; approve and undo; account deletion; invoice corrections.
- **19 Oct – 25 Oct:** menu wizard; unit conversion and decimal input; phone screen restyle; order costing.
- **26 Oct – 1 Nov:** recipe approve on the phone; more reliable file picks; invoice prices held until the chef approves them; choose Recipe or Invoice on upload.
- **2 Nov – 8 Nov:** invoice review on Capture; price book lock and edit; invoice date and corrections.
- **9 Nov – 15 Nov:** invoice and receipt price reading; photo orientation; Inbox dismiss and duplicate receipts; recipe capture checks.
- **16 Nov – 22 Nov:** better photo and receipt reading; lists for copy, print, and station boards; pack counts and honest "No price" on the order sheet; dark and light theme.
- **23 Nov – 29 Nov:** scale a recipe batch to a cover count; Price Book import and manual price add; locked chef prices; case vs unit costing; paste-text capture; recipe library in the menu picker.
- **30 Nov – 6 Dec:** yield matching and the recipe scaling engine; recipe paste; recipe card and house variations; selling price and food cost on dishes; linking components into a plate.

X: [@Ygen_AI](https://x.com/Ygen_AI)
