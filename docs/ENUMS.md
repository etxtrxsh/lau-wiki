# 📋 Enums Reference

Enums are predefined constants provided by the Lau engine. Use them with the `Enum.` prefix.

---

## Enum.Direction

Used for drone movement commands.

```lau
Enum.Direction.North   -- Move up (Z decreases)
Enum.Direction.South   -- Move down (Z increases)
Enum.Direction.East    -- Move right (X increases)
Enum.Direction.West    -- Move left (X decreases)

-- Example usage
drone.move(Enum.Direction.North)
drone.move(Enum.Direction.South)
```

---

## Enum.Seed

Plantable seeds and their effects.

```lau
Enum.Seed.Wheat
Enum.Seed.Potato
Enum.Seed.Carrot
Enum.Seed.Apple
Enum.Seed.Pineapple
Enum.Seed.Cactus
-- ... and more (dynamic in-game)

-- Example usage
drone.plant(Enum.Seed.Wheat)
market.buySeed(Enum.Seed.Apple)
```

**Note:** Seed names are dynamic - check in-game for full list!

---

## Enum.Gear

Farming tools and equipment.

```lau
Enum.Gear.WateringCan    -- Waters plants
Enum.Gear.Fertilizer     -- Increases growth
Enum.Gear.Sprinkler      -- Automatic watering
-- ... and more (dynamic in-game)

-- Example usage
drone.useItem(Enum.Gear.WateringCan)
market.buyGear(Enum.Gear.Fertilizer)
```

**Note:** Gear names are dynamic - check in-game for full list!

---

## Enum.KeyCode

Keyboard keys for player input events.

```lau
-- Letter keys
Enum.KeyCode.W
Enum.KeyCode.A
Enum.KeyCode.S
Enum.KeyCode.D
Enum.KeyCode.E
Enum.KeyCode.Q
-- ... A through Z

-- Special keys
Enum.KeyCode.Space
Enum.KeyCode.LeftShift
Enum.KeyCode.LeftCtrl
Enum.KeyCode.Tab
Enum.KeyCode.Enter
Enum.KeyCode.Backspace

-- Function keys
Enum.KeyCode.F
Enum.KeyCode.G
Enum.KeyCode.H
-- ... F1 through F12

-- Arrow keys
Enum.KeyCode.Up
Enum.KeyCode.Down
Enum.KeyCode.Left
Enum.KeyCode.Right

-- Example usage
player.input:connect(func(keyCode)
  if keyCode == Enum.KeyCode.E then
    print("E key pressed!")
  end
end)
```

---

## Enum.Camera

Camera target subjects.

```lau
Enum.Camera.Player   -- Focus on player
Enum.Camera.Drone    -- Focus on drone
Enum.Camera.Base     -- Focus on farm base
Enum.Camera.World    -- Free world view

-- Example usage
player.camera(Enum.Camera.Drone)  -- Follow drone
```

---

## Enum.CameraMode

Camera behavior types.

```lau
Enum.CameraMode.Classic   -- Free movement (default)
Enum.CameraMode.Follow    -- Smooth follow subject
Enum.CameraMode.Stable    -- Locked position
Enum.CameraMode.Attach    -- Rigid attachment
Enum.CameraMode.Fixed     -- Stationary view

-- Example usage
player.cameraMode(Enum.CameraMode.Follow)
```

---

## Enum.ClickType

Mouse button types.

```lau
Enum.ClickType.Left    -- Primary (left) button
Enum.ClickType.Right   -- Secondary (right) button
Enum.ClickType.Mid     -- Middle button (scroll wheel)

-- Example usage (Requires playerV2)
playerV2.clicked:connect(func(button, x, z)
  if button == Enum.ClickType.Left then
    print("Left clicked at: " + x + ", " + z)
  end
end)
```

---

## Enum.DroneStatus

Drone operational states (used with async mode).

```lau
Enum.DroneStatus.Busy   -- Drone is performing an action
Enum.DroneStatus.Sleep  -- Drone is idle and ready

-- Example usage with async mode
--!ndrone
while true do
  if drone.status() == Enum.DroneStatus.Sleep then
    drone.doFlip()
  end
  task.wait(0.1)
end
```

---

## Quick Reference Table

| Enum | Values | Used For |
|------|--------|----------|
| **Direction** | North, South, East, West | `drone.move()` |
| **Seed** | Wheat, Potato, Apple, ... | `drone.plant()`, `market.buySeed()` |
| **Gear** | WateringCan, Fertilizer, ... | `drone.useItem()`, `market.buyGear()` |
| **KeyCode** | W, A, S, D, Space, ... | `player.input` event |
| **Camera** | Player, Drone, Base, World | `player.camera()` |
| **CameraMode** | Classic, Follow, Stable, ... | `player.cameraMode()` |
| **ClickType** | Left, Right, Mid | `playerV2.clicked` event |
| **DroneStatus** | Busy, Sleep | `drone.status()` |

---

## Common Enum Usage Patterns

### Movement Loop

```lau
varol directions = {
  Enum.Direction.North,
  Enum.Direction.East,
  Enum.Direction.South,
  Enum.Direction.West
}

for index, direction inpairs(directions) do
  drone.move(direction)
  print("Moving " + tostring(index))
  task.wait(1)
end
```

### Check Key Presses

```lau
player.input:connect(func(keyCode)
  if keyCode == Enum.KeyCode.E then
    print("E pressed")
  elseif keyCode == Enum.KeyCode.Space then
    print("Space pressed")
  end
end)
```

### Safe Async Execution

```lau
--!ndrone

while true do
  if drone.status() == Enum.DroneStatus.Sleep then
    drone.move(Enum.Direction.East)
  end
  task.wait(0.1)
end
```

---

**Note:** Some enum values are dynamic and may change based on in-game updates. Check the game for the latest seed and gear names!