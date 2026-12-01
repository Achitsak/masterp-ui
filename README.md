# Masterp UI

A GUI library for Roblox scripts — landscape-first, Thai/English, saves settings, hidden with `gethui`.

![menu](images/menu.png)

## Load

```lua
local UI = loadstring(game:HttpGet("https://cdn.masterpx.xyz/s/files/masterp-wl/lib/ui-masterp-wl.lua"))()
```

## Quick start

```lua
local Win = UI:Window({
    Title = "My Script",
    Subtitle = "v1.0",
    Game = "myscript",   -- folder where settings are saved
    Accent = "coral",    -- coral amber lime mint sky blue violet rose red black
    ToggleKey = "RightControl",
})

local Tab = Win:Tab({ Title = "Main", Icon = "home" })
local Sec = Tab:Section("Farming")

Sec:Toggle({ Title = "Auto farm", Icon = "zap", Key = "Farm", Default = true,
    Callback = function(on) print(on) end })
```

The window is **resizable** — drag the handle at the bottom-right corner. A tab with two or more sections lays out in two columns when wide enough, otherwise one full-width column.

### Section placement

Pin a section to a column, or make it full-width below the columns. Each keeps its own header. Collapses to a single column automatically when the window is narrow.

```lua
Tab:Section({ Title = "Left side",  Side = "left"  })
Tab:Section({ Title = "Right side", Side = "right" })
Tab:Section({ Title = "Full row",   Side = "full"  })  -- spans both columns, goes underneath
Tab:Section("Auto")                                    -- no Side = auto-balanced
sec:SetSide("left")                                    -- change at runtime
```

### Window options

| Key | Default | Notes |
|-----|---------|-------|
| `Title` / `Subtitle` / `Logo` | — | header text and logo letter |
| `Game` | `"ui"` | folder for the settings file |
| `Accent` | `"coral"` | `coral amber lime mint sky blue violet rose red black`, or a `Color3` |
| `Language` | `"th"` | `"th"` or `"en"` |
| `ToggleKey` | `RightControl` | key to show/hide the window |
| `Save` | `true` | `false` disables the settings file |
| `Resizable` | `true` | `false` removes the resize handle |
| `OnClose` | — | if set, the close button shows a confirm dialog |

## Components

```lua
Sec:Toggle({ Title = "Enabled", Key = "On", Callback = function(v) end })

Sec:Button({ Title = "Warp", Callback = function() end })

Sec:Slider({ Title = "Speed", Min = 0, Max = 100, Default = 60, Unit = "%", Key = "Spd",
    Callback = function(v) end })

Sec:Dropdown({ Title = "Zone", Values = { "A", "B", "C" }, Default = "A", Key = "Zone",
    Callback = function(v) end })

Sec:Dropdown({ Title = "Items", Multi = true, Values = { "Gem", "Coin" }, Default = { "Gem" },
    Callback = function(t) end })   -- multi-select

Sec:Input({ Title = "Name", Placeholder = "Player1", Key = "Name",
    Callback = function(s) end })

Sec:Keybind({ Title = "Warp", Default = "H", Key = "Warp",
    Callback = function() end })

Sec:Label({ Title = "Status", Value = "Running" })
Sec:Paragraph({ Title = "Note", Content = "Long text that wraps across lines." })
```

## Language / accent pickers (built in)

```lua
Sec:Language({ Icon = "globe" })   -- Thai/English dropdown
Sec:Accent()                       -- accent-colour dropdown
```

Any text can be bilingual:

```lua
Sec:Toggle({ Title = { th = "ออโต้ฟาร์ม", en = "Auto farm" } })
Win:SetLanguage("en")
Win:SetAccent("sky")
```

![settings](images/settings.png)

## Saving settings

Give an element a `Key` and its value is saved to `workspace/masterp-wl/<Game>/<player name>/settings.json` automatically, and loaded back on the next run.

```lua
Win:Get("Farm")        -- read a value
Win:Set("Farm", true)  -- set a value
Win.Flags.Farm         -- shorthand read
```

## Notify

```lua
Win:Notify("Done", "Farm", 3)
```

## HUD (status-only mode)

![hud](images/hud.png)

```lua
local Hud = UI:Hud({ Title = "My Script", Subtitle = "Chapel", Accent = "sky",
    Status = "Running" })

local g = Hud:Group("Now")
local doing = g:Row("Doing", "Farming zone 3")
local hook = g:Row("Hooks", "OK", "good")          -- good / warn / bad / colour
Hud:Group("Account"):Row("Gold", UI.Short(512490000)) -- 512.49M
local xp = Hud:Group("Progress"):Progress("Prestige", 0.2)
Hud:Log("Ready at Chapel")

doing:Set("Warping home")
hook:Set("Empty", "bad")
xp:Set(0.8)
Hud:SetStatus("Idle", "warn")
```

Use it alongside the full menu — `Win:Hud({ ... })` — then show/hide with `Hud:SetVisible(true)`.

## Misc

```lua
UI.Short(1250000)   -- "1.25M"
UI.Icons            -- table of icon names
Win:Destroy()
```

Icons accept a Lucide name (`"home"`, `"zap"`) or an rbxassetid (`"rbxassetid://123"`).
