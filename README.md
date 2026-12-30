# PoE2 Crafting Bench

A single-file crafting bench for **Path of Exile 2**. Open `index.html` in a browser — no build, no server, no account. Your ledger lives in your browser's localStorage.

一个单文件《流放之路 2》做装台：浏览器打开 `index.html` 即可用，账本保存在本地 localStorage，不联网、不上传。

**Live demo:** https://ninesober.github.io/poe2-craft-bench/ — the bench itself, running as a static page.

## What it does

- **Crafting ledger** — track items in progress, materials consumed and their cost (priced in Exalted Orbs, converted at the exchange rate you enter), sale prices and unlinked trades.
- **Plan round-trip** — export a compact text summary of items that need pricing or planning ("copy for analysis"), then paste back a five-column plan to apply it. Plans are version-checked; a stale or mismatched plan is rejected instead of silently applied.
- **Backup & restore** — export the full ledger as one text block and restore it on another browser or device. Restore replaces the whole batch (no merge), and the format is versioned.
- **Item data built in** — bases, currencies, omens, runes and other crafting materials with icons and names in English / Traditional Chinese / Simplified Chinese, all embedded in the file.

## What it deliberately does not do

- **No live pricing.** This is the manual edition: it never calls the trade site, and newly added materials are priced by hand at the current rate you enter. Costs already recorded keep the rate they were booked at.
- **No sync.** There is no server side. Two browsers hold two ledgers; move data with backup & restore, and treat one copy as the source of truth.

## Usage

1. Download `index.html` (or clone this repo) and open it in any modern browser. It also works when hosted on any static file host.
2. Set your Divine ↔ Exalted rate, add items, and record materials as you craft.
3. Before switching devices, use **More → Copy backup**, and paste it into the empty bench on the new device.

## Notes

- Clearing browser data or changing the page origin (domain/port) makes the saved ledger invisible — export backups before you move.
- Item icons and reference data are derived from community data published by [Exiled Exchange 2](https://github.com/Kvan7/Exiled-Exchange-2). This is an unofficial fan tool, not affiliated with Grinding Gear Games.

## License

MIT
