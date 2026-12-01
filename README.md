# Masterp UI

ไลบรารี GUI สำหรับสคริปต์ Roblox — แนวนอน รองรับไทย/อังกฤษ เซฟตั้งค่าได้ ซ่อนด้วย `gethui`

![menu](images/menu.png)

## โหลด

```lua
local UI = loadstring(game:HttpGet("https://cdn.masterpx.xyz/s/files/masterp-wl/lib/ui-masterp-wl.lua"))()
```

## เริ่มต้น

```lua
local Win = UI:Window({
    Title = "My Script",
    Subtitle = "v1.0",
    Game = "myscript",   -- โฟลเดอร์เซฟตั้งค่า
    Accent = "coral",    -- coral amber lime mint sky blue violet rose red black
    ToggleKey = "RightControl",
})

local Tab = Win:Tab({ Title = "หลัก", Icon = "home" })
local Sec = Tab:Section("ฟาร์ม")

Sec:Toggle({ Title = "ออโต้ฟาร์ม", Icon = "zap", Key = "Farm", Default = true,
    Callback = function(on) print(on) end })
```

## Components

```lua
Sec:Toggle({ Title = "เปิดใช้", Key = "On", Callback = function(v) end })

Sec:Button({ Title = "วาร์ป", Callback = function() end })

Sec:Slider({ Title = "ความเร็ว", Min = 0, Max = 100, Default = 60, Unit = "%", Key = "Spd",
    Callback = function(v) end })

Sec:Dropdown({ Title = "โซน", Values = { "A", "B", "C" }, Default = "A", Key = "Zone",
    Callback = function(v) end })

Sec:Dropdown({ Title = "ของ", Multi = true, Values = { "Gem", "Coin" }, Default = { "Gem" },
    Callback = function(t) end })   -- เลือกหลายอัน

Sec:Input({ Title = "ชื่อ", Placeholder = "Player1", Key = "Name",
    Callback = function(s) end })

Sec:Keybind({ Title = "วาร์ป", Default = "H", Key = "Warp",
    Callback = function() end })

Sec:Label({ Title = "สถานะ", Value = "กำลังทำงาน" })
Sec:Paragraph({ Title = "หมายเหตุ", Content = "ข้อความยาวๆ ตัดบรรทัดเอง" })
```

## เปลี่ยนภาษา / สี (ใส่เอง)

```lua
Sec:Language({ Icon = "globe" })   -- dropdown ไทย/อังกฤษ
Sec:Accent()                       -- dropdown เลือกสีหลัก
```

ข้อความทุกตัวใส่ 2 ภาษาได้:

```lua
Sec:Toggle({ Title = { th = "ออโต้ฟาร์ม", en = "Auto farm" } })
Win:SetLanguage("en")
Win:SetAccent("sky")
```

![settings](images/settings.png)

## เซฟตั้งค่า

ใส่ `Key` ให้ element แล้วค่าจะถูกเซฟลง `workspace/masterp-wl/<Game>/<ชื่อผู้เล่น>/settings.json` อัตโนมัติ และโหลดกลับตอนรันครั้งหน้า

```lua
Win:Get("Farm")        -- อ่านค่า
Win:Set("Farm", true)  -- ตั้งค่า
Win.Flags.Farm         -- อ่านค่าแบบสั้น
```

## แจ้งเตือน

```lua
Win:Notify("เสร็จแล้ว", "ฟาร์ม", 3)
```

## HUD (โหมดดูสถานะอย่างเดียว)

![hud](images/hud.png)

```lua
local Hud = UI:Hud({ Title = "My Script", Subtitle = "Chapel", Accent = "sky",
    Status = "ทำงาน" })

local g = Hud:Group("กำลังทำ")
local doing = g:Row("ตอนนี้", "ฟาร์มโซน 3")
local hook = g:Row("ตะขอ", "ปกติ", "good")        -- good / warn / bad / สี
Hud:Group("บัญชี"):Row("ทอง", UI.Short(512490000)) -- 512.49M
local xp = Hud:Group("ความคืบหน้า"):Progress("จุติ", 0.2)
Hud:Log("พร้อมที่ Chapel")

doing:Set("วาร์ปกลับบ้าน")
hook:Set("หมด", "bad")
xp:Set(0.8)
Hud:SetStatus("พัก", "warn")
```

ใช้คู่เมนูหลักก็ได้ — `Win:Hud({ ... })` แล้วกดเปิด/ปิดด้วย `Hud:SetVisible(true)`

## อื่นๆ

```lua
UI.Short(1250000)   -- "1.25M"
UI.Icons            -- ตารางชื่อไอคอน
Win:Destroy()
```

ไอคอนใส่ชื่อ Lucide (`"home"`, `"zap"`) หรือ rbxassetid (`"rbxassetid://123"`) ก็ได้
