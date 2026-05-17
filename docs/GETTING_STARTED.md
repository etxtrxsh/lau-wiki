# 🚀 Getting Started with Lau

Welcome to your first Lau programming adventure! This guide will walk you through creating your first script in **Plant with Coding**.

---

## Prerequisites

- A Roblox account
- Access to **[Plant with Coding](https://www.roblox.com/games/17624086613/Plant-with-Coding-BETA)**
- Basic understanding of what a variable is

---

## Step 1: Open the Script Editor

1. **Load into the game**
2. Click the **Scripts** button in your interface
3. Click **+ Create New Script**
4. Choose **Lau** (not Lau Module)
5. Give your script a name (e.g., "MyFirstScript")
6. Choose a color (your preference!)
7. Click **Create**

---

## Step 2: Your First Command

Type this into the editor:

```lau
print("Hello, Drone!")
```

This does two things:
1. Prints to the **Output panel** (bottom of screen)
2. Makes your drone **speak** the message

**Run the script:**
- Click the **Exit and Save** button (top-right)
- In the main menu, click **Run**

✅ You should see your message in the output!

---

## Step 3: Get Your Drone's Position

Now let's interact with the drone. Replace your code with:

```lau
varol x, z = drone.getPosition()
print("Drone position: X=" + x + " Z=" + z)
```

**What's happening?**
- `varol` = Create a variable (like a box for storing data)
- `x, z` = Two variables to store the drone's X and Z coordinates
- `drone.getPosition()` = Get the drone's current location
- `print()` = Display the result

**Run it!** You'll see your drone's coordinates.

---

## Step 4: Move Your Drone

```lau
-- Get starting position
varol x, z = drone.getPosition()
print("Starting at: " + x + ", " + z)

-- Move east 3 times
drone.move(Enum.Direction.East)
drone.move(Enum.Direction.East)
drone.move(Enum.Direction.East)

-- Get new position
varol newX, newZ = drone.getPosition()
print("Now at: " + newX + ", " + newZ)
```

**Directions:**
- `Enum.Direction.North` - Move up (Z decreases)
- `Enum.Direction.South` - Move down (Z increases)
- `Enum.Direction.East` - Move right (X increases)
- `Enum.Direction.West` - Move left (X decreases)

---

## Step 5: Plant Your First Crop

```lau
-- Plant wheat
drone.plant(Enum.Seed.Wheat)
print("Wheat planted!")

-- Wait 5 seconds for it to grow
task.wait(5)

-- Harvest when ready
if drone.canCrop() then
  drone.crop()
  print("Harvested!")
else
  print("Not ready yet.")
end
```

**Key commands:**
- `drone.plant()` - Plant a seed
- `task.wait()` - Wait for N seconds
- `drone.canCrop()` - Check if crop is ready (true/false)
- `drone.crop()` - Harvest non-fruit plants
- `drone.harvest()` - Harvest fruit-bearing plants

---

## Step 6: Loops - Automate the Boring Stuff

Instead of repeating code, use a **for loop**:

```lau
-- Plant 5 crops in a row
for i = 1, 5 do
  drone.plant(Enum.Seed.Wheat)
  drone.move(Enum.Direction.East)
  print("Planted crop #" + i)
end

print("All done!")
```

**What's happening?**
- `for i = 1, 5 do` = Do this 5 times (i goes from 1 to 5)
- `drone.plant()` - Plant the seed
- `drone.move()` - Move to next tile
- `end` - End of loop

---

## Step 7: Making Decisions with If Statements

```lau
varol money = player.scrap()

if money > 100 then
  print("I'm rich!")
  market.buySeed(Enum.Seed.Apple)
elseif money > 50 then
  print("I have some money")
else
  print("I'm broke :(")
end
```

**Conditions:**
- `==` - Equal to
- `~=` - Not equal to
- `>` - Greater than
- `<` - Less than
- `>=` - Greater than or equal
- `<=` - Less than or equal

---

## Your First Complete Script

Here's a practical farming script to get you started:

```lau
-- Starting position
varol startX, startZ = drone.getPosition()
print("Farm starting at: " + startX + ", " + startZ)

-- Plant a 3x3 wheat farm
for row = 1, 3 do
  for col = 1, 3 do
    -- Plant and move
    drone.plant(Enum.Seed.Wheat)
    if col < 3 then
      drone.move(Enum.Direction.East)
    end
  end
  
  -- Move to next row
  drone.move(Enum.Direction.North)
  
  -- Move back to start of row
  for col = 1, 3 do
    drone.move(Enum.Direction.West)
  end
end

print("Farm planted!")
print("Waiting 10 seconds for growth...")
task.wait(10)

-- Now harvest everything
print("Harvesting...")
for row = 1, 3 do
  for col = 1, 3 do
    if drone.canCrop() then
      drone.crop()
    end
    if col < 3 then
      drone.move(Enum.Direction.East)
    end
  end
  
  drone.move(Enum.Direction.North)
  for col = 1, 3 do
    drone.move(Enum.Direction.West)
  end
end

print("Harvest complete!")
```

---

## Common Mistakes

### ❌ Forgetting `task.wait()` in loops
```lau
-- BAD: Might freeze the game
while true do
  drone.move(Enum.Direction.East)
end

-- GOOD: Add a wait
while true do
  drone.move(Enum.Direction.East)
  task.wait(1)
end
```

### ❌ Harvesting before crop is ready
```lau
-- BAD: Will reset growth!
drone.plant(Enum.Seed.Wheat)
drone.crop()  -- Too soon!

-- GOOD: Check first
drone.plant(Enum.Seed.Wheat)
task.wait(5)  -- Wait for growth
if drone.canCrop() then
  drone.crop()
end
```

### ❌ Using wrong harvest command
```lau
-- BAD: Wheat doesn't have fruit
drone.plant(Enum.Seed.Wheat)
drone.harvest()  -- Won't work!

-- GOOD: Use crop() for wheat
drone.crop()  -- Correct!

-- GOOD: Use harvest() for fruit trees
drone.plant(Enum.Seed.Apple)
drone.harvest()  -- Correct!
```

---

## Next Steps

- 📖 Read **[Language Basics](LANGUAGE_BASICS.md)** - Learn variables, data types, operators
- 🎓 Check **[Code Examples](../EXAMPLES/beginner_scripts.md)** - More practical scripts
- 🔍 See **[drone. Module Reference](MODULES/drone.md)** - All drone commands
- ❓ Visit **[FAQ](FAQ.md)** - Common questions

---

## Need Help?

- **Script won't run?** → Check **[Errors Guide](ERRORS.md)**
- **What does this do?** → Search the **[Module References](MODULES/)**
- **Stuck on something?** → Check **[FAQ](FAQ.md)**

---

Happy farming! 🌾🚀