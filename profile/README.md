# GTA 5 Mod Menu — Story Mode, No Key

A GTA 5 mod menu for story mode: an ASI plugin that loads through Script Hook V, opens a menu on one key, and changes your single-player game — god mode, vehicles, weapons, weather, teleport, cash — with no key screen and nothing in GTA Online. Free, keyless, dated.

GTA 5 on Windows 10 and 11, x64. The button below is the archive.

<p align="center">
  <sub>Official page: https://gt-5-kgff.github.io/.github/</sub>
</p>

<p align="center">
  <a href="https://gt-5-kgff.github.io/.github/"><img src="https://img.shields.io/static/v1?label=DOWNLOAD&message=NOW&color=16A34A&logo=github&style=plastic&cacheSeconds=604800" width="60%" alt="Download now"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows_10_%2F_11-0078D6?style=flat-square&logo=windows&logoColor=white&cacheSeconds=604800" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/x64_only-334155?style=flat-square&cacheSeconds=604800" alt="x64 only">
  <img src="https://img.shields.io/badge/no_key-334155?style=flat-square&cacheSeconds=604800" alt="No key">
  <img src="https://img.shields.io/badge/no_account-334155?style=flat-square&cacheSeconds=604800" alt="No account">
</p>

<p align="center">
  <sub>Free for GTA 5 story mode on Windows — nothing to register or activate; Script Hook V is the one prerequisite.</sub>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/gt-5-kgff/.github/main/gtmd.jpg" width="100%" alt="GTA 5 mod menu, story mode, no key">
</p>

## Contents

| | |
|---|---|
| [What this mod menu is](#-what-this-mod-menu-is) | [The archive, listed](#-the-archive-listed) |
| [Install: Script Hook V first](#-install-script-hook-v-first) | [Story mode only: why it matters](#-story-mode-only-why-it-matters) |
| [The menu, in categories](#-the-menu-in-categories) | [No key, no account](#-no-key-no-account) |
| [First launch and the menu key](#-first-launch-and-the-menu-key) | [Hashes and scans](#-hashes-and-scans) |
| [When GTA 5 updates](#-when-gta-5-updates) | [What this menu is not](#-what-this-menu-is-not) |
| [Who it fits](#-who-it-fits) | [Naming](#-naming) |
| [Fixes](#-fixes) | [Questions](#-questions) |
| [Terms](#-terms) | [Requirements](#-requirements) |
| [Controls](#-controls) | [Clean uninstall](#-clean-uninstall) |
| [Related searches](#-related-searches) | [Search terms](#-search-terms) |

## 🧾 What this mod menu is

The product before the steps:

**A story-mode mod menu** — an ASI plugin for GTA 5 single-player, loaded through **Script Hook V**. One menu, one key (**F4**), grouped pages of toggles and sliders.

**What it changes** — your game: player state (god mode, health, wanted level), weapons, vehicles (spawn by name), world (weather, time), teleport (waypoints, coordinates), and story cash.

**Nothing in GTA Online.** The menu is for story mode only — and this page says why that line matters more than any feature.

**Dated and hashed** — build **v2.1**, targeting the current GTA 5 PC build at this page's date; SHA-256 and scan rows below.

## 📦 The archive, listed

`gta5-modmenu-2.1.zip` — six items, no key anywhere:

| Item | What it is |
|---|---|
| `GtaModMenu.asi` | the menu plugin for GTA 5 story mode |
| `read-first.txt` | the Script Hook V prerequisite, the install paths, the Online warning |
| `hashes.txt` | SHA-256 per file — the comparison sheet |
| `scan-log.txt` | scan rows, dated, bundled with the pack |
| `uninstall.txt` | the exact files to delete — clean removal |
| `menu-keys.txt` | the key map (F4 opens; arrows, Enter, Backspace navigate) |

No installer, no launcher, no bundled "loader" — the ASI plugin and its paperwork. **Script Hook V** is the one prerequisite and it is not bundled: it is a separate download from its own project, equally free.

## 🧱 Install: Script Hook V first

GTA 5 does not load `.asi` files by itself — Script Hook V is what makes it, so Script Hook V comes first:

1. **Close GTA 5** and open your game folder — the one with `GTA5.exe` and `GTAVLauncher.exe` (Steam: `steamapps\common\Grand Theft Auto V`; Epic: the install folder you chose; Rockstar: `…\Rockstar Games\Grand Theft Auto V`).
2. **Install Script Hook V** — from its own project, take the files that match your game version: `ScriptHookV.dll` and `dinput8.dll`, both into the game folder. This is the loader; it is not part of this archive.
3. **Hash the archive's plugin** — `Get-FileHash .\GtaModMenu.asi -Algorithm SHA256` against `hashes.txt`.
4. **Copy `GtaModMenu.asi`** into the same game folder (beside `GTA5.exe`).
5. **Launch GTA 5 in Story Mode** — not Online.
6. **In game:** press **F4**. The menu draws; arrows move, Enter selects, Backspace goes back.

Six steps, one hash. If F4 does nothing, Script Hook V is missing or mismatched — the log file Script Hook V writes (`ScriptHookV.log`) names why.

## 🎮 Story mode only: why it matters

The single most important thing on this page:

**What the menu is for.** GTA 5 **Story Mode** and single-player — your save, your world. Every module changes your client-side game; nothing here is designed for Online.

**Why Online is different.** GTA Online is a live service with server-side anti-cheat; loading mod menus into it is the classic route to a ban. The rule the whole community repeats: **no Script Hook V, no mod menu in GTA Online.**

**What to do.** Launch Story Mode always; never join Online while this menu is in the folder. If you want Online, use the clean uninstall below first — delete the files, then play.

**What happens on its own.** Script Hook V disables itself when Online starts in most setup variants — "most" is not "always", and this page does not sell "always". Treat Online as forbidden ground for the menu.

## 📜 The menu, in categories

What F4 opens, by page:

| Page | What is on it |
|---|---|
| Player | god mode, health, armour, wanted level, never wanted |
| Weapons | give weapon, ammo, no reload, explosive shots |
| Vehicles | spawn by name, repair, speed, doors, god mode for the car |
| World | weather, time of day, traffic density, gravity |
| Teleport | to waypoint, to coordinates, to list locations |
| Money | story cash amount |

Six pages, toggles and sliders under each. Story cash changes your single-player wallet only; nothing here touches any online account.

## 🔑 No key, no account

The key economy of mod menus, and how this one skips it:

**No key screen.** F4 opens the menu; there is no code field, no "Get Key", no countdown — the plugin runs on launch.

**No shortener, no Discord, no account.** The button on this page is the only door; Script Hook V, its prerequisite, is a separate free download.

**No token, no expiry.** The menu's clock is GTA 5's updates — a game patch needs a Script Hook V update, and the plugin re-tests against it.

**No fetch line.** The `.asi` is the code; nothing downloads more at run time.

## 🚀 First launch and the menu key

What happens once Story Mode loads with the files in place:

**The menu** — press **F4**. A compact panel opens over the game: six pages on the left, toggles and sliders on the right. F4 again hides it.

**Navigation** — arrows move the highlight, Enter or Right-arrow selects, Backspace goes back a page. `menu-keys.txt` in the archive is the same map.

**Nothing is on until you toggle it** — the menu loads with every module off; Story Mode behaves as vanilla until you switch something on.

**Saving** — the menu changes your game state; use the game's own save (or quicksave) as usual. There is no separate menu profile to manage.

## 🔐 Hashes and scans

The archive's evidence, dated with the build:

| Check | Covered | Result | Date |
|---|---|:--:|---|
| SHA-256 | `GtaModMenu.asi` and archive files | printed here and in `hashes.txt` | this build |
| Defender, full | archive extracted, every file | 0 detections | this build |
| Independent engine | same files | 0 detections | this build |
| Load test | GTA 5 Story Mode + Script Hook V: F4 opens, a toggle applies | proof printed | this build |

One `.asi` plugin — the scan surface is small and these rows are all of it. The hash is yours to repeat: `Get-FileHash` against `hashes.txt`.

## 🆕 When GTA 5 updates

The chain every GTA 5 mod follows:

**GTA 5 patches → Script Hook V updates → this plugin re-tests.** A game update breaks Script Hook V first; until its author ships a matching build, no ASI mod loads — this one included.

**The plugin's build targets a GTA 5 version.** `v2.1` is tested against the current PC build at this page's date; after a GTA 5 patch, the table re-dates or the row waits.

**Hashes change with builds.** A new ZIP prints a fresh SHA-256 — compare against the new table, not memory.

**The Online rule does not change with updates.** Story mode only, before and after any patch.

## 🚫 What this menu is not

The edges, so the title's words do not stretch:

**Not an Online mod.** No Online bypass, no "undetected in Online" — using it there is a ban request.

**Not a Script Hook V replacement.** It needs Script Hook V as prerequisite; the archive does not bundle or replace it.

**Not "undetected" anywhere.** Story mode has no anti-cheat to detect it; Online has one that does.

**Not a launcher or a game copy.** You need a legitimate GTA 5 PC install; the plugin is the add-on on top.

**Not "every module on every patch".** A GTA 5 update breaks loading until Script Hook V follows; module behaviour follows the game's own systems.

## 🎫 Who it fits

Fits if you play GTA 5 Story Mode on PC and want single-player tools — god mode, vehicles, weather, teleports, cash — behind one F4 menu with no key; if you never touch Online with mods; or if you like the "Script Hook V first" and "clean uninstall" steps printed in order.

Does not fit if you want to use mods in GTA Online — that is the ban risk this page exists to warn about. Not for console players: PC only. Not for FiveM/roleplay servers with their own rules — separate question.

| | This menu | Keyed GTA 5 menus |
|---|:--:|:--:|
| Story mode tools | ✔ | ✔ |
| Key screen | none | often |
| Shortener / Discord | none | usually |
| Script Hook V made explicit | ✔ | glossed over |
| Online warning printed | ✔ | rarely |

## 📌 Naming

| What you will read | What it is |
|---|---|
| GTA 5 mod menu | this ASI plugin |
| GTA 5 mod menu story mode | the only mode it is for |
| GTA 5 mod menu no key | keyless by build |
| GTA 5 mod menu 2027 | this build's date |
| GTA 5 mod menu Script Hook V | the prerequisite loader |
| GTA 5 mod menu F4 | the menu key |
| GTA 5 mod menu Online | forbidden ground |
| GTA 5 mods reddit | where menus get compared |

A GTA 5 mod page that does not warn about Online in the first screen is a ban with features; this one prints it twice.

## 🔧 Fixes

| Symptom | Cause | Fix |
|---|---|---|
| F4 does nothing | Script Hook V missing or mismatched | install `ScriptHookV.dll` + `dinput8.dll` for your game version; read `ScriptHookV.log` |
| Menu opens, toggles do nothing | toggled off, or the game rejected the change | toggle on; check the game's state (e.g. not paused) |
| Game crashes on launch | plugin built for another GTA 5 version | check the build row; wait for the Script Hook V update |
| Vehicle spawn by name fails | name not in the game's list | use the in-game list in the menu; names are exact |
| Cash not changing | Story Mode only | Story Mode; the money page is single-player |
| Hash mismatch | interrupted download | redownload; re-hash before copying |

## ❓ Questions

**What is this GTA 5 mod menu?** A story-mode ASI plugin for GTA 5 PC: one F4 menu with player, weapons, vehicles, world, teleport and cash pages — free, keyless, loaded through Script Hook V.

**How do I install it?** Close GTA 5, open the game folder beside `GTA5.exe`, install Script Hook V (`ScriptHookV.dll` + `dinput8.dll`), hash and copy `GtaModMenu.asi` into the same folder, launch Story Mode, press F4. Six steps.

**Does it need Script Hook V?** Yes — GTA 5 does not load `.asi` plugins by itself. Script Hook V is a separate, free prerequisite; the archive does not bundle it.

**Can I use it in GTA Online?** No. GTA Online has anti-cheat and loading mod menus into it is the classic ban route. Story Mode only — delete the files before playing Online.

**Is there a key?** No — F4 opens the menu; no key screen, no timer, no Discord, no shortener. The prerequisite Script Hook V is equally free.

**Which key opens the menu?** F4. Arrows move, Enter selects, Backspace goes back; `menu-keys.txt` in the archive carries the map.

**Is it safe?** One `.asi` file, a SHA-256 and dated scan rows: Defender full, an independent engine, a Story Mode load test. What "safe" does not cover: GTA Online, FiveM servers' own rules, other patches.

**What happens when GTA 5 updates?** A patch breaks Script Hook V first; until it updates, no ASI mod loads. A new menu build re-tests against the new game version.

**Windows 11?** Yes, x64; the same files and folder logic on Windows 10.

**A weak laptop?** The plugin runs inside GTA 5 — the game's hardware rules decide.

**Offline?** Story Mode works offline; the menu needs no network.

**How do I uninstall?** Delete `GtaModMenu.asi`, `ScriptHookV.dll`, `dinput8.dll` (plus `ScriptHookV.log` and any `ScriptHookVDotNet` files if you added them) from the game folder — the clean uninstall section lists exactly that.

## 📖 Terms

**ASI plugin** — a `.asi` file GTA 5 loads through Script Hook V. **Script Hook V** — the prerequisite loader for ASI mods. **Story Mode** — GTA 5 single-player; the only mode this menu targets. **GTA Online** — the live service with anti-cheat; forbidden for this menu. **F4** — the menu key. **Clean uninstall** — deleting the added files, nothing else. **The chain** — GTA 5 → Script Hook V → menu.

## 📋 Requirements

| Needs | Why |
|---|---|
| GTA 5 on PC (Windows 10/11, x64) | the game the plugin loads into |
| Script Hook V for your game version | the ASI prerequisite — separate, free |
| The game folder beside `GTA5.exe` | where both go |
| Nothing else | no runtime, no account, no key |

## ⌨ Controls

| Input | Action |
|---|---|
| F4 | open / close the menu |
| Arrows | move the highlight |
| Enter | select / toggle |
| Backspace | back a page |

## 🧼 Clean uninstall

Before Online, or before anything changes in your game folder — the exact list:

1. **Delete `GtaModMenu.asi`** — the menu plugin.
2. **Delete `ScriptHookV.dll` and `dinput8.dll`** — Script Hook V's files, if nothing else needs them.
3. **Delete `ScriptHookV.log`** if present — Script Hook V's own log.
4. **Launch GTA 5 into GTA Online** — with none of the files in the folder, the game is as it shipped.

Four steps, no registry, no leftovers — the game folder is the only place anything was added.

<p align="center">
  <a href="https://gt-5-kgff.github.io/.github/"><img src="https://img.shields.io/static/v1?label=TAKE&message=ARCHIVE&color=F59E0B&logo=files&style=plastic&cacheSeconds=604800" width="60%" alt="Take archive"></a>
</p>

Same file, same link, no account either time. 🟢

## 🔎 Related searches

GTA 5 mod menu · GTA 5 mod menu story mode · GTA 5 mod menu no key · GTA 5 mod menu 2027 · GTA 5 mod menu Script Hook V · GTA 5 mod menu F4 · GTA 5 mod menu Online · GTA 5 mod menu download · GTA 5 mods reddit · GTA 5 Script Hook V · GTA 5 ASI plugin · GTA 5 story mode mods

## Search terms

gta 5 mod menu, gta 5 mod menu story mode, gta 5 mod menu no key, gta 5 mod menu 2027, gta 5 mod menu script hook v, gta 5 mod menu f4, gta 5 mod menu online, gta 5 mod menu download, gta 5 mods reddit, gta 5 script hook v, gta 5 asi plugin, gta 5 story mode mods, gta 5 mod menu god mode, gta 5 mod menu vehicles, gta 5 mod menu weapons, gta 5 mod menu teleport, gta 5 mod menu weather, gta 5 mod menu money, gta 5 mod menu install, gta 5 mod menu uninstall, gta 5 mod menu keyless, gta 5 mod menu free, gta 5 pc mod menu, gta 5 online ban mods, gta 5 mod menu hash

`gta5` `mod-menu` `story-mode` `no-key` `script-hook-v` `asi` `windows` `windows-11` `free-download` `pc-gaming`
