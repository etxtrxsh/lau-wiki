# 📖 Language Basics

Understand the fundamentals of Lau programming.

---

## Variables

Variables are containers for storing data.

### Creating Variables

```lau
-- Use 'varol' to create a variable
varol myNumber = 42
varol myText = "Hello"
varol myBoolean = true
varol myList = {1, 2, 3}
```

### Naming Rules

✅ **Valid names:**
- `myVariable`
- `drone_position`
- `plantCount123`
- CAN use letters, numbers, underscores
- CAN be up to 30 characters

❌ **Invalid names:**
- `myÖVariable` (Turkish characters forbidden)
- `my-variable` (hyphens not allowed)
- `if` (reserved words can't be used)
- `3plants` (can't start with number)

### Reserved Words (Can't Use as Variable Names)

```
varol, func, if, else, elseif, then, end, for, while, do, 
break, continue, return, req, true, false, null, inpairs, 
and, or, not
```

---

## Data Types

### 1. Numbers

```lau
varol integer = 42
varol decimal = 3.14
varol negative = -10

-- Math operations
varol sum = 5 + 3      -- 8
varol product = 4 * 5  -- 20
varol division = 10 / 2 -- 5
varol power = 2 ^ 3    -- 8
varol modulo = 10 % 3  -- 1
varol squareRoot = #4  -- 2
```

### 2. Strings (Text)

```lau
varol message = "Hello, Drone!"
varol multiline = "This is a long text up to 10,000 characters"

-- Concatenation (combining strings)
varol greeting = "Hello" + " " + "World"  -- "Hello World"
varol mixed = "Count: " + 42             -- "Count: 42"

-- String length
varol length = string.len(message)  -- 13
varol shortcut = #message           -- 13 (same thing)
```

### 3. Booleans (True/False)

```lau
varol isReady = true
varol hasFood = false

-- Used in conditions
if isReady then
  print("Ready to go!")
end
```

### 4. Lists (Tables/Arrays)

```lau
-- Numbered list
varol fruits = {"Apple", "Banana", "Cherry"}

-- Named list (Dictionary)
varol drone = {
  ["speed"] = 15,
  ["energy"] = 100,
  ["mode"] = "Automatic"
}

-- Access items
print(fruits[1])        -- "Apple"
print(drone["speed"])   -- 15
print(drone.speed)      -- 15 (dot notation)

-- Add items
list.insert(fruits, "Orange")

-- Get length
print(#fruits)  -- 4
```

### 5. Null

```lau
varol empty = null

if empty == null then
  print("Variable is empty")
end
```

---

## Operators

### Arithmetic Operators

| Operator | Name | Example | Result |
|----------|------|---------|--------|
| `+` | Addition | `5 + 3` | 8 |
| `-` | Subtraction | `10 - 4` | 6 |
| `*` | Multiplication | `3 * 4` | 12 |
| `/` | Division | `20 / 2` | 10 |
| `^` | Exponentiation | `2 ^ 3` | 8 |
| `%` | Modulo (Remainder) | `10 % 3` | 1 |
| `#` | Square Root | `#4` | 2 |

### Comparison Operators

```lau
varol a = 10
varol b = 5

if a == b then print("Equal") end          -- false
if a ~= b then print("Not equal") end      -- true
if a > b then print("A is greater") end    -- true
if a < b then print("A is less") end       -- false
if a >= b then print("A >= B") end         -- true
if a <= b then print("A <= B") end         -- false
```

### Logical Operators

```lau
varol x = 5
varol y = 10

-- AND: Both conditions must be true
if x > 0 AND y > 0 then
  print("Both positive")
end

-- OR: At least one condition must be true
if x < 0 OR y > 0 then
  print("At least one is true")
end

-- NOT: Reverses the condition
if NOT (x == 0) then
  print("X is not zero")
end

-- ⚠️ IMPORTANT: Must use UPPERCASE (AND, OR, NOT)
-- Lowercase (and, or, not) will NOT work!
```

### Assignment & Update Operators

```lau
varol x = 10

-- Standard assignment
x = 20

-- Add and assign
x += 5   -- Same as: x = x + 5 (now 25)

-- Subtract and assign
x -= 3   -- Same as: x = x - 3 (now 22)

-- Multiply and assign
x *= 2   -- Same as: x = x * 2 (now 44)

-- Divide and assign
x /= 4   -- Same as: x = x / 4 (now 11)

-- Power and assign
x ^= 2   -- Same as: x = x ^ 2 (now 121)

-- Modulo and assign
x %= 10  -- Same as: x = x % 10 (now 1)
```

---

## Comments

Comments are notes that don't run as code.

```lau
-- Single line comment

-- Multi-line comment
-- Line 2
-- Line 3

-- Useful for explaining your code
varol droneSpeed = 15  -- Speed in tiles per second
```

---

## Type Conversion

### Convert to Number

```lau
varol text = "42"
varol num = tonumber(text)  -- 42

print(num + 8)  -- 50 (now it's a number)
```

### Convert to String

```lau
varol num = 42
varol text = tostring(num)  -- "42"

print("The answer is " + text)
```

### Check Variable Type

```lau
varol x = 42
print(type(x))  -- "number"

varol y = "hello"
print(type(y))  -- "string"

varol z = {1, 2, 3}
print(type(z))  -- "list"
```

---

## Scope (Where Variables Exist)

Variables have different lifespans depending on where they're created.

### Global Variables

```lau
-- Created at top level - exists everywhere
varol globalVar = "I exist everywhere"

if true then
  print(globalVar)  -- ✅ Works!
end

func myFunc()
  print(globalVar)  -- ✅ Works!
end
```

### Local Variables

```lau
-- Created inside a block - deleted when block ends
if true then
  varol localVar = "I only exist here"
  print(localVar)  -- ✅ Works!
end

print(localVar)  -- ❌ ERROR! Variable was deleted
```

### In Functions

```lau
func doSomething()
  varol localVar = 42  -- Only exists inside function
  return localVar
end

print(doSomething())  -- ✅ Works! (42)
print(localVar)       -- ❌ ERROR! Doesn't exist outside function
```

---

## Operator Priority (Order of Operations)

Operations follow mathematical order of operations.

```lau
varol result = 2 + 3 * 4      -- 14 (multiply first, then add)
varol result2 = (2 + 3) * 4   -- 20 (parentheses first)
```

**Priority (highest to lowest):**
1. Parentheses `()`
2. Exponentiation `^`
3. Multiplication `*`, Division `/`, Modulo `%`
4. Addition `+`, Subtraction `-`
5. Comparison `==`, `~=`, `<`, `>`, etc.
6. NOT
7. AND
8. OR

---

## Multiple Assignment

Assign multiple values at once (useful for drone coordinates):

```lau
-- Get two values in one line
varol x, z = drone.getPosition()
print("Position: " + x + ", " + z)

-- Assign multiple values
varol a, b, c = 1, 2, 3
print(a)  -- 1
print(b)  -- 2
print(c)  -- 3
```

---

## Next Steps

- Read **[Control Structures](CONTROL_STRUCTURES.md)** - Learn if/loops/functions
- See **[Enums Reference](../ENUMS.md)** - All constants
- Check **[Code Examples](../EXAMPLES/beginner_scripts.md)** - Practical scripts

---

**Happy coding!** 🚀