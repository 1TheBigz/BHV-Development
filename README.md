# 📋 BHV Discord Logs
### A fast, clean, and lightweight FiveM → Discord logging system.
### Made by **BHV Development**

---

## 📌 About

**BHV Discord Logs** is a fully-featured Discord webhook logging system for FiveM servers. It captures and sends server events directly to your Discord channels in real time — with clean, readable embeds and zero IP tracking.

Everything is contained in a single Lua file, making it easy to install, edit, and maintain.

---

## ✨ Features

- 📡 Real-time logging from FiveM to Discord via webhooks
- 🔒 **No IP logging** — player IPs are automatically filtered out
- 📦 Single-file setup — everything in one `.lua` file
- 🎨 Clean and organized Discord embeds with colors, timestamps and fields
- 🔄 Built-in webhook queue to prevent Discord rate-limiting
- 📂 14 separate log categories — one webhook per channel
- 🔌 Export function for easy integration with your own scripts
- ⚙️ Standalone — works without ESX, QBCore or any framework

---

## 📁 What Gets Logged

| Category | Webhook Key | Trigger |
|---|---|---|
| ✅ Player Join | `joins` | Automatic |
| ❌ Player Leave | `disconnects` | Automatic |
| 💀 Deaths | `deaths` | Manual event |
| 🔫 Weapons | `weapons` | Manual event |
| 🚗 Vehicles | `vehicles` | Manual event |
| 💰 Economy | `money` | Manual event |
| 🏪 Robberies | `robberies` | Manual event |
| 🛡️ Admin Actions | `admin` | Manual event |
| 🔨 Bans | `bans` | Manual event |
| 💬 Chat | `chat` | Automatic |
| 🎮 Commands | `commands` | Manual event |
| 🌐 Anticheat | `anticheat` | Manual event |
| 📦 Inventory | `inventory` | Manual event |
| ⚙️ Server Start/Stop | `server` | Automatic |

> **Automatic** = Logs on its own without any extra code.
> **Manual event** = You call a `TriggerEvent` in your own scripts where the action happens.

---

## 📥 Installation

1. Download or clone this repository
2. Place the `bhv_discordlogs` folder inside your server's `resources/` directory
3. Open `discordlogs.lua` and fill in your Discord webhook URLs at the top of the file
4. Add the following line to your `server.cfg`:

```
ensure bhv_discordlogs
```

5. Restart your server — you're done!

---

## ⚙️ Configuration

Open `discordlogs.lua` and edit the config section at the top:

```lua
Config.ServerName = "Your Server Name"
Config.ServerLogo = "https://your-logo-url.png"  -- Shows in embed footer

Config.Webhooks = {
    joins       = "YOUR_WEBHOOK_URL",
    disconnects = "YOUR_WEBHOOK_URL",
    deaths      = "YOUR_WEBHOOK_URL",
    -- ... and so on for each category
}

Config.LogChat     = true   -- Log all chat messages
Config.LogCommands = true   -- Log command usage
Config.LogCooldown = 1      -- Seconds between webhooks (rate-limit protection)
```

> 💡 Create a separate Discord channel and webhook for each category to keep your logs organized.

---

## 🔌 Usage in Other Scripts

### Trigger events from server-side scripts

```lua
-- Death
TriggerEvent('discordlogs:death', source, "WEAPON_PISTOL", killerSource)

-- Weapon given/removed
TriggerEvent('discordlogs:weapon', source, "Received weapon", "WEAPON_RIFLE_AK47", 1)

-- Vehicle spawned
TriggerEvent('discordlogs:vehicle', source, "Spawned vehicle", "adder", "BHV-001")

-- Money added/removed
TriggerEvent('discordlogs:money', source, "Received money", 5000, "cash", "Police salary")
TriggerEvent('discordlogs:money', source, "Lost money", 200, "bank", "Bought item")

-- Robbery
TriggerEvent('discordlogs:robbery', source, "Fleeca Bank", "Started")
TriggerEvent('discordlogs:robbery', source, "Fleeca Bank", "Completed")

-- Inventory
TriggerEvent('discordlogs:inventory', source, "Added item", "bread", 2)
TriggerEvent('discordlogs:inventory', source, "Removed item", "water", 1)

-- Admin action
TriggerEvent('discordlogs:admin', source, "Kick", "PlayerName", "Rule violation")

-- Ban
TriggerEvent('discordlogs:ban', source, "PlayerName", "steam:xxx discord:yyy", "Cheating", "7 days")

-- Anticheat
TriggerEvent('discordlogs:anticheat', source, "Abnormal speed", "Speed: 999 m/s")

-- Command used
TriggerEvent('discordlogs:command', source, "heal", "self")
```

### Trigger events from client-side scripts

```lua
TriggerServerEvent('discordlogs:death',     "WEAPON_PISTOL", nil)
TriggerServerEvent('discordlogs:inventory', "Added item", "bread", 1)
TriggerServerEvent('discordlogs:command',   "car", "adder")
```

### Custom log using the export

Use this to send a log from any category with your own title, description and fields:

```lua
exports['discordlogs']:Log(
    'admin',                  -- Webhook category (must match a key in Config.Webhooks)
    '🔧 Custom Title',        -- Embed title
    'Custom description here',-- Embed description
    10181046,                 -- Color in decimal (see Config.Colors in the file)
    {
        { name = "Field 1", value = "Value 1", inline = true },
        { name = "Field 2", value = "Value 2", inline = true },
    }
)
```

---

## 🎨 Available Colors

| Name | Decimal | Preview |
|---|---|---|
| `green` | `3066993` | ✅ Success / Joins |
| `red` | `15158332` | ❌ Deaths / Bans |
| `yellow` | `16705372` | ⚠️ Warnings |
| `blue` | `3447003` | 💬 Chat / Commands |
| `orange` | `15105570` | 🚨 Robberies / Weapons |
| `purple` | `10181046` | 🛡️ Admin |
| `cyan` | `1752220` | 🚗 Vehicles |
| `pink` | `15418782` | 📦 Inventory |
| `lime` | `5025616` | 💰 Money added |

---

## 🔒 Privacy

BHV Discord Logs is built with player privacy in mind:

- ❌ IP addresses are **never logged**
- ✅ Only logged identifiers: Steam, Discord, License
- ✅ No data is stored on any external server — logs go directly to your own Discord

---

## 📋 File Structure

```
bhv_discordlogs/
├── fxmanifest.lua     # Resource manifest
└── discordlogs.lua    # All config, logic and events in one file
```

---

## ❓ FAQ

**Does this work with ESX / QBCore?**
Yes — BHV Discord Logs is fully standalone. It works with any framework or no framework at all.

**Can I add my own log categories?**
Yes! Add a new key to `Config.Webhooks` and use `exports['discordlogs']:Log('yourkey', ...)` anywhere in your scripts.

**What happens if the webhook URL is wrong or missing?**
The log is silently skipped. No errors will appear in your server console.

**Will this cause lag or performance issues?**
No. All webhook requests are sent through a queue system on a separate thread, so they never block your server.

---

## 📄 License

This resource is made and maintained by **BHV Development**.
Free to use on your server. Do not redistribute or resell without permission.

---

<div align="center">
  <b>Made with ❤️ by BHV Development</b>
</div>
