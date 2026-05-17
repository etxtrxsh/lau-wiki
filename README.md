# 🌱 Lau Wiki - Unofficial Documentation

An **unofficial comprehensive wiki and API reference** for the **Lau programming language** used in the Roblox game **[Plant with Coding](https://www.roblox.com/games/17624086613/Plant-with-Coding-BETA)**.

This wiki is **community-maintained** and provides detailed documentation, code examples, and guides for learning and mastering Lau.

---

## 📚 Documentation Structure

### Getting Started
- **[Getting Started Guide](docs/GETTING_STARTED.md)** - Your first Lau script
- **[Language Basics](docs/LANGUAGE_BASICS.md)** - Syntax, variables, data types
- **[Control Structures](docs/CONTROL_STRUCTURES.md)** - If statements, loops, functions
- **[Pragmas & Async Mode](docs/PRAGMAS.md)** - Non-blocking drone execution

### Module Reference
Complete API documentation for every module:

| Module | Description | Purchasable |
|--------|-------------|-------------|
| **[drone.](docs/MODULES/drone.md)** | Movement, farming, sensors | ❌ Free |
| **[droneV2.](docs/MODULES/droneV2.md)** | Advanced animations, locking, swapping | ✅ Paid |
| **[player.](docs/MODULES/player.md)** | Inventory, stats, communication | ✅ Paid |
| **[playerV2.](docs/MODULES/playerV2.md)** | Events, leaderboards, utilities | ✅ Paid |
| **[market.](docs/MODULES/market.md)** | Buy/sell seeds and gears | ✅ Paid |
| **[game.](docs/MODULES/game.md)** | Weather, server info, events | ✅ Paid |
| **[math.](docs/MODULES/math.md)** | Random, abs, floor, min, max, clamp | ✅ Paid |
| **[string.](docs/MODULES/string.md)** | Text manipulation | ✅ Paid |
| **[list.](docs/MODULES/list.md)** | List operations | ✅ Paid |
| **[task.](docs/MODULES/task.md)** | Delays, timing, timestamps | ✅ Paid |
| **[cache.](docs/MODULES/cache.md)** | Temporary session RAM | ✅ Paid |
| **[data.](docs/MODULES/data.md)** | Persistent cloud storage | ✅ Paid |
| **[http.](docs/MODULES/http.md)** | Web requests to APIs | ✅ Paid |

### Learning Resources
- **[Code Examples - Beginner](docs/EXAMPLES/beginner_scripts.md)** - Simple farming automation
- **[Code Examples - Advanced](docs/EXAMPLES/advanced_automation.md)** - Complex patterns & optimization
- **[Enums Reference](docs/ENUMS.md)** - All constants (Direction, Seed, Gear, etc.)
- **[Game Mechanics](docs/GAME_MECHANICS.md)** - Coordinates, farming logic, growth stages
- **[Error Types & Solutions](docs/ERRORS.md)** - Common errors and how to fix them
- **[FAQ](docs/FAQ.md)** - Frequently asked questions

---

## 🚀 Quick Start

### Your First Script

```lau
-- Simple farming script
varol x, z = drone.getPosition()
print("Drone at position: " + x + ", " + z)

-- Move and plant
drone.move(Enum.Direction.East)
drone.plant(Enum.Seed.Wheat)

-- Wait for growth and harvest
task.wait(5)
if drone.canCrop() then
  drone.crop()
  print("Harvested!")
end
```

→ **[Full Getting Started Guide](docs/GETTING_STARTED.md)**

---

## 🔗 Links

| Resource | Link |
|----------|------|
| Game on Roblox | https://www.roblox.com/games/17624086613/Plant-with-Coding-BETA |
| This Wiki (GitHub) | https://github.com/etxtrxsh/lau-wiki |

---

**Last Updated:** 2026-05-17  
**Wiki Version:** 1.0.0  
**Game Status:** BETA

*Made with 🌱 by the Lau community. Learn to code through farming!*