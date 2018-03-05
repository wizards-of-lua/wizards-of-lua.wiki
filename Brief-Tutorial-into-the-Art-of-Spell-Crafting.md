## Printing to Screen

```lua
/lua print("hello")
```

## Doing some Calculations
```lua
/lua print(12*12)
```

## Using Variables
```lua
/lua a=12; b=20; print(a*b)
```

## Using For-Loops
```lua
/lua a=12; for b=1,10 do print(a*b); end
```

## Printing the Wizard's (your own) Position
```lua
/lua print(spell.owner.pos)
```

## Printing the Spell's Position
```lua
/lua print(spell.pos)
```

## Inspecting tha Block at the Spell's Position
```lua
/lua print(inspect(spell.block))
```

## Inspecting the Item in the Wizard's Main Hand
```lua
/lua print(inspect(spell.owner.mainhand))
```

## Inspecting the Wizard (into Depth 2)
```lua
/lua print(inspect(spell.owner, {depth=2}))
```

## Placing or Replacing a Block
```lua
/lua spell.block=Blocks.get("diamond_ore")
```

## Creating a Pillar of Blocks
```lua
/lua b=Blocks.get("diamond_ore"); dir="UP"; h=10; for i=1,h do spell.block=b; spell:move(dir); end
```

## Copying a Block (simple)
```lua
/lua b=spell.block; spell:move("UP"); spell.block=b
```

## Creating a Particle Cloud
```lua
/lua while true do spell:execute("/particle instantSpell ~ ~ ~ 0 0 0 0 1 force"); sleep(1); end
```

## Listing all Active Spells 
```lua
/wol spell list
```

## Breaking an Active Spell 
```lua
/wol spell break bySid <Spell-ID>
```


