# Useful Snippets

## Table of Contents

* [Limit the # of clones in a TSU](#limit-the--of-clones-in-a-tsu)
* [Easy iteration through group members](#easy-iteration-through-group-members)
* [Get a spell's cost](#get-a-spells-cost)
* [Range checking](#range-checking)
* [Get WeakAuras to help you track CDs](#get-weakauras-to-help-you-track-cds)
* [Acquiring the region of a WeakAuras clone](#acquiring-the-region-of-a-weakauras-clone)
* [GCD Lookup](#gcd-lookup)
* [Getting Boss Units (e.g on council fights)](#getting-boss-units-eg-on-council-fights)
* [Getting dynamic info from non-active triggers](#getting-dynamic-info-from-non-active-triggers)
* [Useful reference info on the Global table](#useful-reference-info-on-the-global-table)

## Limit the # of clones in a TSU

This will also allow a parent dynamic group to sort them by order of creation.

```lua
function(allstates, ...)
  --do some stuff
  --maybe decision trees or whatever
  local newState = {
    --state info goes here
    show = true,
    index = 0, --this bit is important
  }
  tinsert(allstates, newState)
  --this functions as a queue; the oldest clones will be deleted first
  for _,v in pairs(allstates) do
    v.index = v.index + 1
    v.changed = true
    if v.index > cloneLimit then --where cloneLimit is some number > 0
      v.show = false
    end
  end
  return true
end
```

## Easy iteration through group members

```LUA
for unit in WA_IterateGroupMembers() do
  print(UnitName(unit))
end
```

## Get a spell's cost

On 5.4.8, `GetSpellInfo` returns the spell cost in position four and the power type in position six. Put this helper in **Actions → On Init**.

```lua
aura_env.GetCost = function(spellID, powerType)
  if not spellID then return end
  local _, _, _, cost, _, kind = GetSpellInfo(spellID)
  if kind == (powerType or UnitPowerType("player")) then
    return cost
  end
end
```

Call `aura_env.GetCost(spellID)` for the player’s current resource or pass a second argument to select a different power type. A missing spell or mismatched power type returns `nil`.

## Range checking

Use the **Range Check** trigger to test the distance to a unit.

For group proximity, you can also use the global **Range Check** condition.

If you do need to do some range checking in custom functions then you can also use the WeakAuras functions to simplify things:

```LUA
WeakAuras.IsSpellInRange(116, "target") -- Frostbolt
```

This is very similar to the regular Blizzard function but allows the use of spellIDs or spell names. Returns a single value of nil, 0, or 1 for invalid target, out of range, in range respectively.

```LUA
WeakAuras.GetRange(unit)
```

This returns the estimated minimum and maximum distance in yards. Either bound can be `nil` when the library lacks a suitable measurement.

```LUA
WeakAuras.CheckRange(unit, range, operator)
```

Allows to check if in or out of a given distance from the target. Give a unit, range number and either ">=" or "<=". Returns boolean.

### General info on range checking without using WeakAuras-specific functions

Use `IsSpellInRange` with a spell your character knows. This example checks Frostbolt on a mage.

```LUA
function()
    return IsSpellInRange((GetSpellInfo(116)), "target") == 1
end
```

While a simple item range check would be:

```LUA
function()
    return IsItemInRange(33278, "target") == 1
end
```

### Example

To check whether at least three other group members are within 30 yards, use a custom Status trigger set to **Every Frame**. The example checks the group at most once every 0.3 seconds.

```LUA
function()
  if not aura_env.last or aura_env.last < GetTime() - 0.3 then
    aura_env.last = GetTime()
    local count = 0
    for unit in WA_IterateGroupMembers() do
      if not UnitIsUnit("player", unit) and WeakAuras.CheckRange(unit, 30, "<=") then
        count = count + 1
      end
    end
    aura_env.count = count
  end
  return aura_env.count and aura_env.count >= 3
end
```

Honourable mentions for range checking go to:
  • `UnitInRange("unit")` which checks a generic distance for group members only (generally, are people close enough to be healed?)
  • `CheckInteractDistance("unit", distIndex)` which can be used to check some set distances like within range to trade/follow etc.


## Get WeakAuras to help you track CDs

In **Actions → On Init**, register the spell you want to track.

```lua
WeakAuras.WatchSpellCooldown(116)
```

Enter `SPELL_COOLDOWN_READY:116` or `SPELL_COOLDOWN_CHANGED:116` in the custom trigger’s event list. The first argument after the event name is the spell ID.

## Acquiring the region of a WeakAuras clone

*NOTE* - `aura_env.region` now returns the correct region for clones as well as normal Auras. this makes the following much less frequently needed.

Especially useful for TSU auras.

```LUA
WeakAuras.GetRegion(auraID, cloneID)
```

If this is being used within a code block that's specific to the clone (i.e. Custom Text, Custom Animations, On Show/Hide) then you can simply use `WeakAuras.GetRegion(aura_env.id, aura_env.cloneId)`

## GCD Lookup

Compare the spell’s expiration time with the global cooldown (GCD). On this client WeakAuras uses spell ID `61304` for the GCD.

```lua
local start, duration = GetSpellCooldown(spellID)
local gcdStart, gcdDuration = GetSpellCooldown(61304)
local onCooldown = start and gcdStart and start + duration > gcdStart + gcdDuration
```


This can also be done with the assistance of a couple of WeakAuras functions. Putting `WeakAuras.WatchGCD()` in an Aura's "On Init" gives access to:

```LUA
local start, duration = GetSpellCooldown(spellID)
if duration and duration > 0 and duration ~= WeakAuras.gcdDuration() then
    --We ARE on CD
else
    --We ARE NOT on CD
end
```

## Getting Boss Units (e.g on council fights)

Put this into Actions - On Init - custom

```LUA
local aura_env = aura_env
local GetBossInfo = function()
    aura_env.bossUnit = {}
    for i = 1,5 do
        local unit = "boss"..i
        if UnitExists(unit) then
            local npcID = tonumber(string.sub(UnitGUID(unit) or "", 6, 10), 16)
            if npcID then
                aura_env.bossUnit[npcID] = unit
            end
        end
    end
end
local spawnChecker = CreateFrame("Frame")
spawnChecker:RegisterEvent("INSTANCE_ENCOUNTER_ENGAGE_UNIT")
spawnChecker:SetScript("OnEvent", GetBossInfo)
GetBossInfo()
```

The 5.4.8 client stores the NPC ID in hexadecimal characters 6 through 10 of the GUID. Check that the boss has a unit token before looking up its target.

```lua
local boss = aura_env.bossUnit[71543] -- Immerseus
if boss and UnitIsUnit("player", boss .. "target") then
  print("Immerseus is targeting you")
end
```

## Getting dynamic info from non-active triggers

If you ever need to get dynamic info from a trigger and `aura_env.states` isn't an option:

```LUA
local states = WeakAuras.GetTriggerStateForTrigger(AuraId, triggernum)
```
This will provide a table containing all the clone states carried by the specified trigger. For a regular non-cloning trigger the single state will have an empty string for its key.

## Useful reference info on the Global table

Use `/dump VAR_NAME` in game to check their contents.

- `ICON_LIST`: Raid target marker texture paths
- `RAID_CLASS_COLORS`: Default colour info for classes
- `COMBATLOG_DEFAULT_COLORS.schoolColoring` : Default colour info for damage schools
