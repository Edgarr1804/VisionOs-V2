<div align="center">

# VisionOSLib V2

**Dark visionOS-Inspired Roblox Luau UI Library · Dynamic Island · Damped Spring Physics**

![Version](https://img.shields.io/badge/Version-V2.0-1D4ED8?style=for-the-badge&labelColor=161B22)
![Platform](https://img.shields.io/badge/Platform-Roblox%20Luau-0E7490?style=for-the-badge&labelColor=161B22)
![UI](https://img.shields.io/badge/UI-visionOS%20Glass-059669?style=for-the-badge&labelColor=161B22)
[![Discord](https://img.shields.io/badge/Discord-Edgar-5865F2?style=for-the-badge&logo=discord&logoColor=white&labelColor=161B22)](https://discord.com/users/640119921392746502)

</div>

---

## Overview

**VisionOSLib V2** is the major upgrade to VisionOS V1 — rebuilt with an obsidian accent-matched Dynamic Island pill, smooth spring pop-up transitions, full live theming, Spotlight command search (`Ctrl + K`), flag-based JSON config persistence, and a complete set of interactive controls.

---

## Quick Start

```lua
local VisionOS = loadstring(game:HttpGet("https://raw.githubusercontent.com/Edgarr1804/VisionOs-V2/main/source"))()

local Window = VisionOS:CreateWindow({
	Title = "My Hub",
	Version = "V2.0",
	Size = Vector2.new(640, 420),
	Accent = "blue",          -- "blue" | "cyan" | "emerald" | "rose" | "violet" | "amber" | "silver" | "#HEX" | Color3
	Glass = "balanced",       -- "clear" | "balanced" | "deep"
	Dock = "top",             -- "top" | "left"
	ToggleKey = Enum.KeyCode.RightShift,
	ConfigFolder = "MyHub_Configs",
	Sounds = true,
	Spotlight = true,
})

local Main = Window:AddTab({
	Title = "Main",
	Subtitle = "Controls & Overview",
	Icon = "grid",            -- "grid" | "list" | "user" | "music" | "spark" | "mic" | "settings"
})

local Card = Main:AddCard({
	Title = "Player",
	Description = "Press Ctrl+K to open Spotlight search",
})

Card:AddToggle({
	Text = "Auto Sprint",
	Default = false,
	Flag = "autoSprint",
	Callback = function(state)
		print("Auto Sprint:", state)
	end,
})

Card:AddSlider({
	Title = "WalkSpeed",
	Min = 16,
	Max = 100,
	Step = 0.5,
	Default = 16,
	Suffix = " ws",
	Flag = "walkSpeed",
	Callback = function(val)
		print("WalkSpeed:", val)
	end,
})

Card:AddDropdown({
	Title = "Mode",
	Options = { "Smooth", "Snappy", "Floaty" },
	Default = "Smooth",
	Multi = false,
	Search = false,
	Flag = "mode",
	Callback = function(val)
		print("Mode:", val)
	end,
})

Card:AddKeybind({
	Title = "Quick Action",
	Default = Enum.KeyCode.F,
	Flag = "quickKey",
	Callback = function()
		Window:Notify("Action", "Keybind triggered", 2)
	end,
})

Card:AddColorPicker({
	Title = "Accent Color",
	Default = "#2D91FF",
	Flag = "accentHex",
	Callback = function(col)
		Window:SetAccent(col)
	end,
})
```

---

## What's New in V2 (vs. V1)

- `[+]` Added `Card:AddDropdown` (single-select & `Multi = true` multi-select, built-in search filter, `:Refresh(newOptions)`)
- `[+]` Added `Card:AddKeybind` (live key capture, `Esc`/`Backspace` to clear, `Callback` & `OnChanged`)
- `[+]` Added `Card:AddColorPicker` (live swatch, preset palette dots, and `#RRGGBB` input)
- `[+]` Added `Card:AddLabel`, `Card:AddParagraph`, and `Card:AddDivider`
- `[+]` Added **Flag-Based Config System** (`Flag` on any control + `Window:SaveConfig`, `Window:LoadConfig`, `Window:GetFlags`)
- `[+]` Added **Spotlight Command Bar** (`Ctrl + K` auto-indexing tabs, toggles, buttons, and custom `Window:AddCommand`)
- `[+]` Added smooth spring pop-up entrance on `CreateWindow()` and local tactile UI sounds (`opts.Sounds`)
- `[+]` Expanded Accent Themes (`violet`, `amber`, `silver`, raw `Color3`, and `#HEX`) with full live re-theming across the entire UI
- `[~]` Upgraded `Card:AddToggle` to an iOS-style sliding pill switch
- `[~]` Upgraded collapsed Dynamic Island pill to deep obsidian glass matched to the active accent
- `[~]` Converted side rail to a scrollable container (`ScrollingFrame`) for 10+ tabs
- `[~]` Fixed hover-peek infinite pill width bug, drag `input.Changed` connection leak, and fractional slider float formatting

---

## API Reference

### Window Methods

| Method | Description |
| :--- | :--- |
| `VisionOS:CreateWindow(opts)` | Creates and animates in a new visionOS window. |
| `Window:AddTab({ Id, Title, Subtitle, Icon })` | Adds a sidebar tab and returns a `Tab` object. |
| `Window:SetExpanded(bool)` | Expands or collapses the window into the Dynamic Island pill. |
| `Window:SetHidden(bool)` | Hides the UI and shows the floating `Show UI` restore chip. |
| `Window:SetStatus(text, color?)` | Updates the header status badge and collapsed pill subtitle. |
| `Window:SetAccent(themeOrColor)` | Live-switches accent (`"blue"`, `"cyan"`, `"emerald"`, `"rose"`, `"violet"`, `"amber"`, `"silver"`, `"#HEX"`, or `Color3`). |
| `Window:SetGlass(preset)` | Live-switches glass opacity (`"clear"`, `"balanced"`, `"deep"`). |
| `Window:SetDock(mode)` | Docks the window to `"top"` or `"left"`. |
| `Window:SetSounds(bool)` | Enables or disables tactile UI sounds. |
| `Window:Notify(title, text, duration?, accent?)` | Displays a toast card (or inline Dynamic Island alert when collapsed). |
| `Window:AddCommand(name, desc, fn)` | Registers a custom command in the `Ctrl + K` Spotlight bar. |
| `Window:ToggleSpotlight()` | Opens or closes the Spotlight command bar. |
| `Window:SaveConfig(name)` | Saves all flagged control values to `<ConfigFolder>/<name>.json`. |
| `Window:LoadConfig(name)` | Loads and applies saved values from `<ConfigFolder>/<name>.json`. |
| `Window:GetFlags()` | Returns a serializable table of all current flagged values. |
| `Window:Destroy()` | Disconnects all events and destroys all ScreenGuis cleanly. |

---

### Card Components

| Method | Key Options | Returns |
| :--- | :--- | :--- |
| `Tab:AddCard(opts)` | `Title`, `Description` | `Card` |
| `Card:AddButton(opts)` | `Text`, `Accent`, `Callback` | `TextButton` |
| `Card:AddToggle(opts)` | `Text`, `Default`, `Color`, `Flag`, `Callback` | `{ Set, Get, Button }` |
| `Card:AddSlider(opts)` | `Title`, `Min`, `Max`, `Step`, `Default`, `Suffix`, `Flag`, `Callback` | `{ Set, Get }` |
| `Card:AddInput(opts)` | `Placeholder`, `Default`, `Flag`, `Callback` | `TextBox, { Set, Get, Box }` |
| `Card:AddCycle(opts)` | `Title`, `Options`, `Default`, `Flag`, `Callback` | `TextButton, { Set, Get, Button }` |
| `Card:AddDropdown(opts)` | `Title`, `Options`, `Default`, `Multi`, `Search`, `Flag`, `Callback` | `{ Set, Get, Refresh }` |
| `Card:AddKeybind(opts)` | `Title`, `Default`, `Flag`, `Callback`, `OnChanged` | `{ Set, Get }` |
| `Card:AddColorPicker(opts)` | `Title`, `Default`, `Flag`, `Callback` | `{ Set, Get }` |
| `Card:AddLabel(text)` | `text` | `{ Set, Label }` |
| `Card:AddParagraph(title, body)` | `title`, `body` | `{ Set }` |
| `Card:AddDivider()` | — | `Frame` |

---

<div align="center">

**Author:** Edgar &nbsp;·&nbsp; **GitHub:** [Edgarr1804](https://github.com/Edgarr1804)

</div>
