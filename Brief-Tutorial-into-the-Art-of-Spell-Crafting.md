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

## Inspecting a Block
```lua
/lua print(inspect(spell.block))
```

## Inspecting the Wizard
```lua
/lua print(inspect(spell.owner))
```

## Placing or Replacing a Block
```lua
/lua spell.block="diamond_ore"
```

## Creating a Pillar of Blocks
```lua
/lua b="diamond_ore"; dir="UP"; h=10; for i=1,h do spell.block=b; spell:move(dir); end
```

## Copying a Block (simple)
```lua
/lua b=spell.block; spell:move("UP"); spell.block=b
```

## Creating a Particle Cloud
```lua
/lua while true do spell:execute("/particle instantSpell ~ ~ ~ 0 0 0 0 1 force"); sleep(1); end
```






