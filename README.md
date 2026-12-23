# Postal v4.3.0 — Hour of Twilight port

<p align="center">
  <img src="https://github.com/user-attachments/assets/4cb79011-1734-45c6-a541-cccbeaff0f52" alt="Postal icon" width="64" height="64"/>
</p>

<p align="center">
  <b>Enhanced mailbox support for World of Warcraft 3.3.5a (WotLK).</b><br>
  <i>Backport of Postal v4.3.0 from WotLK Classic.</i>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#modules">Modules</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#license">License</a>
</p>

### About

**Postal** improves the default mailbox interface with tools for bulk mail
handling, contacts management, autocomplete, mail forwarding, and more.

This repository is the **Hour of Twilight port of Postal v4.3.0**, maintained by
**Bengele2**. It is based on Keoo's [backport to WoW 3.3.5a](https://github.com/Keoo88/Postal-3.3.5-backport)
of Postal v4.3.0 from WotLK Classic.

### Hour of Twilight

This version is adapted to the Hour of Twilight (HoT) client. Changes from the 3.3.5a backport:

- BlackBook shows archetypes (name and colour) instead of WotLK classes for alts and guild members, and no longer errors on names without a class colour.
- Alts are saved with their archetype, since `UnitClass` can return a stale stock class on HoT.
- OpenAll's "Open mail from the Postmaster" option also opens item mail from Customer Support (e.g. dungeon challenge rewards).

Edits in the code are marked `-- HoT:`.

### Features

- 📬 **OpenAll** — open mail of selected types (AH, with attachments, etc.). Shift-click - no filters.
- ✅ **Select** — checkboxes, bulk open/return. Shift - range, Ctrl - all from sender.
- 📋 **BlackBook** — contacts next to To: field, autocomplete from Alts, Friends, Guild.
- ⚡ **Express** — Shift-click - take, Ctrl-click - return, Alt-click - attach from bags.
- 🔗 **CarbonCopy** — copy mail contents.
- 🚫 **DoNotWant** — shows return or delete on expiry.
- 🛡 **TradeBlock** — block trades and guild invites at mailbox.
- 📝 **Wire** — auto-fill subject with coin amount.
- 💰 **Rake** — gold summary from opened mail.
- 📤 **Forward** — forward mail to another character.
- 📎 **QuickAttach** — quick-attach trade items; default recipient per type.
- ⚙ **Profile system** — per-character or shared profiles.

### Installation

1. Download the latest release (or clone this repository).
2. Extract the archive.
3. **Important:** GitHub ZIP extracts as `Postal-HoT-master`.
   Rename it to **`Postal`**. WoW requires the folder name to match the addon.
4. Move the `Postal` folder into:
   ```
   \Interface\AddOns\
   ```


### Modules

| Module | Description |
| --- | --- |
| BlackBook | Contact list, Alts tracking, autocomplete |
| CarbonCopy | Copy mail contents |
| DoNotWant | Expiry/return icons on inbox items |
| Express | Keyboard shortcuts (Shift/Ctrl/Alt-click) |
| Forward | Forward mail to another character |
| OpenAll | Bulk-open mail by type with filters |
| QuickAttach | Quick-attach trade items |
| Rake | Gold earned summary |
| Select | Checkboxes + bulk open/return |
| TradeBlock | Block trades at mailbox |
| Wire | Auto-fill subject with coin amount |

### Usage

| Input | Action |
| --- | --- |
| **Right-click** Postal icon (top-right of mailbox) | Open settings menu |
| **Shift-click** inbox item | Take item/money |
| **Ctrl-click** inbox item | Return mail |
| **Alt-click** inventory item | Attach to outgoing mail |
| **Shift-click** OpenAll button | Open all mail (ignore filters) |

### Changelog (backport)

**v4.3.0** — initial backport (WotLK Classic → 3.3.5a)
- Replaced all `C_Container.*`/`C_Item.*` calls with old API + version guards
- Fixed `GetInboxItem` unpacking (5 returns in all WoW versions)
- Fixed `GetSendMailItem` unpacking (4 returns in WotLK, no `itemID`)
- Fixed `GetContainerItemID` → `GetContainerItemLink` + `strmatch` in WotLK paths
- Fixed Express bag button hooks (WotLK XML stores direct function refs — per-button `RawHookScript` instead of global `RawHook`)
- Fixed Alt+Click auto-send matching (texture+count instead of itemID)
- Fixed QuickAttach type matching (itemType/subType strings from `GetItemInfo` positions 6/7)
- Fixed `xpcall` extra-arg bug (Lua 5.1)
- Fixed Lua 5.1 closure `...` scoping
- Fixed all nil-global guards
- Fixed Forward.lua: `MailEditBox.ScrollBox` → `SendMailBodyEditBox` (Cata+ structure absent in 3.3.5)
- Fixed Wire.lua ruRU locale patterns (double quantifier `%d++`)
- `select(10, GetContainerItemInfo)` → only 7 returns in WotLK
- `locked` check as number `== 1`, not boolean

### Compatibility

- Built and tested on **WoW 3.3.5a** (Interface `30300`).
- Built for WoW 3.3.5a. Should work on any WotLK private server.

### License

Released under the terms of the original Postal license (MIT).

### Credits

- Hour of Twilight port and maintainer: **Bengele2**
- Original addon: **Xinhuan**
- Contributors: Ammo, Rabbit, Grennon, Mikk, oscarucb, Jonny, Mr.Mole
- WotLK 3.3.5 backport: **Keoo**
- Discord (3.3.5 backport): https://discord.gg/sKpJbUrsvR
- Libraries: LibStub, CallbackHandler-1.0, AceAddon-3.0, AceEvent-3.0,
  AceDB-3.0, AceHook-3.0, AceLocale-3.0

