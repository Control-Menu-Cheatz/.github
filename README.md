<p align="center">
  <a href="#tabs">Menu tabs</a> · <a href="#overview">Overview</a> · <a href="#keywords">Keywords</a> · <a href="#setup">Setup</a> · <a href="#reqs">Requirements</a> · <a href="#fix">Fixes</a> · <a href="#faq">FAQ</a>
</p>

<h1 align="center">🎛️ Control Menu Cheatz — External Menu for Control on Windows</h1>

[![Download Control Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

<p align="center"><b>Stats, resources and encounter data — offline, your save, your pace.</b></p>
<p align="center"><sub>Menu Cheatz · 2026 edition · Windows 10 / 11 · 64-bit</sub></p>

A trainer menu for Control: stats, resources, items and quality-of-life toggles for a single-player run. Built for the second playthrough and for testing a build without farming it first.

> **What this is:** an external menu for **Control** — four tabs, a readable config beside the executable, one profile per playstyle, and nothing written outside its own folder.

| | |
|---|---|
| Product | Control Menu Cheatz |
| Type | trainer menu for a single-player action game |
| Game | Control |
| Platform | Windows 10 / 11, 64-bit |
| Edition | 2026 |
| Status | Concept build |

---

<a id="tabs"></a>
## ✨ Menu tabs

Four tabs, eight options each. Expand a tab for the full list.

<details>
<summary><b>👁️ Vision & info</b> — 8 options</summary>

- Glow outline as an alternative to boxes
- Box thickness, fill opacity and distance fade controls
- Streamproof rendering so the overlay stays out of captures
- Vehicle and emplacement markers by type
- Loot and objective highlighting with per-category filters
- Off-screen direction arrows for threats behind you
- Player boxes with health and armour bars
- Grenade and utility markers with a fuse readout

</details>

<details>
<summary><b>🧰 Trainer controls</b> — 8 options</summary>

- Speed and jump multipliers with a safe ceiling
- God mode toggle with a damage-type breakdown
- Teleport to map marker
- Save backup taken before the first edit of a session
- Infinite health, stamina and focus as separate switches
- Per-save profile slots so two characters keep separate values
- No reload and instant scope-in
- Experience and level adjustment

</details>

<details>
<summary><b>📈 Progression</b> — 8 options</summary>

- Experience and level adjustment
- Reputation and faction values
- Save backup before the first edit
- Crafting material amounts
- Per-save profile slots
- Currency and resource editing
- Unlock helper for abilities and perks
- Skill and attribute point allocation

</details>

<details>
<summary><b>🎛️ Menu & profiles</b> — 8 options</summary>

- Font size and language hints for non-English Windows
- Log viewer with severity filtering
- Profiles storing the whole menu layout, not one tab
- Click-through mode while the menu is collapsed
- Plain-text config files you can diff and back up
- Multi-profile slots for different playstyles
- Tabs with a search box across every module
- Menu scale, opacity and theme controls

</details>

---

<a id="overview"></a>
## 📖 Overview

A second playthrough is where a single-player game either opens up or becomes a chore. The menu exists for that fork: skip the grind, test an idea, look at the numbers behind an encounter, and keep the parts that are actually interesting.

A note on the external design: the menu runs as its own process, draws over the game window, and reads only what it needs. That is why the build ships as a folder with a launcher rather than a patched binary — and it is also why the whole thing can be removed with one directory delete, leaving nothing in the registry.

The honest boundary: this is a concept build. Behaviour follows the game's own patches, specific version numbers are not promised, and a value a patch changes has to be re-checked in the config.

---

<a id="edition"></a>
## 🆕 2026 Edition — What Changed

- Menu rebuilt as a single external process — the game is read, never patched
- Tabs replaced the old flat list, with a search field across every module
- Profiles now store the whole layout instead of one tab's values
- Config split into plain-text files beside the launcher
- Panic key rebound to a single press with a full reset of every tab

---

<a id="keywords"></a>
## 🔍 SEO Keywords

control menu cheatz, control menu cheats, control cheat menu, control mod menu, control menu, control cheats, control hacks, control cheat panel, control cheat download, control menu download 2026, control cheats 2026, control trainer, control trainer download, control god mode, control god mode download, control infinite stamina

control infinite stamina download, control item spawner, control item spawner download, control stat editor, control stat editor download, control save editor, control save editor download, control esp, control esp download, control teleport, control teleport download, control no clip, control no clip download, control speed hack, control speed hack download, control mod menu download

control cheat panel download, control trainer menu, control trainer menu download, control external trainer, control external trainer download, control cheat features, control menu tabs, control cheat overlay, control external overlay, control cheat config, control cheat profile, control menu settings, control cheat guide, control cheat setup, control cheat tutorial, control cheat not working

control cheat update, control cheat reddit, control cheat github, control cheat working, control menu cheatz download, control best cheats, control cheat pc, control cheat windows 10, control cheat windows 11, control cheat system requirements

---

<a id="setup"></a>
## 📥 Setup

```text
1. Use the Download for PC button at the top of this page
2. Extract outside Program Files — the menu writes to its own config
3. Right-click Menu.exe → Run as Administrator
4. Start Control and load into a practice or offline session
5. Press the menu key, enable one tab, then save the profile
```

- **Not into Program Files.** Windows protects the folder and the menu needs write access to `config/`.
- **Antivirus exclusions** if the launcher is flagged — packed executables attract heuristic hits.
- **Keep a default profile.** An untouched layout is the only honest baseline for comparison.

## Files

```text
control-menu-cheatz/
├── Menu.exe               # overlay host, external to the game
├── config/                # aim.ini, vision.ini, keys.ini
├── profiles/              # one file per playstyle
├── logs/                  # rotating, severity-filtered
└── media/                 # screenshots and captures
```

---

<a id="reqs"></a>
## 🖥️ Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
      | RAM | 16 GB | 32 GB |
      | GPU | GTX 1660 Super / RX 5600 XT | RTX 3070 / RX 6800 XT |
| Privileges | Administrator | Administrator |

---

<a id="fix"></a>
## 🛠️ Fixes

| Problem | Fix |
|---|---|
| Menu does not open | Run as Administrator; add the folder to exclusions |
| Overlay not visible | Start the menu before the game window appears |
| Aim feels too strong | Raise smoothing and lower the FOV radius |
| Vision tab costs frames | Reduce draw distance and disable skeletons |
| Keys stop responding | Keep the game window focused; check the hotkey editor |
| Menu key does nothing | The bind was changed — reset `keys.ini` |
| Settings not saved | The folder is read-only; move it out of Program Files |
| Nothing works after a patch | A patch shifted values; check for a refreshed build |

---

<a id="faq"></a>
## ❓ FAQ

**Is this single-player only?**  
Yes. It is built for offline saves and is not designed for any online mode.

**Will it corrupt my save?**  
It takes a backup before the first edit of a session; keep your own copy as well.

**Can I revert?**  
Yes — restore the backup, or toggle the value back.

**What does external mean?**  
The trainer reads and writes values at runtime; game files stay as installed.

**Where is the config stored?**
In `config/` beside the executable, as plain text you can diff and back up.

**How do I remove it?**
Delete the folder. Nothing is registered system-wide and no service remains.

---

[![Download Control Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

<p align="center"><sub>Control Menu Cheatz · external menu · 2026</sub></p>
