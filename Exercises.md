## Hello World
```/lua print("Hello, world!")```

## Hello World using ```say()```
```/lua spell.say("Hello, world!")```

## Creating some Particles
```/lua spell.particle("smoke")```

## Creating a constant Particle Source
```/lua while true do spell.particle("smoke"); sleep(1); end```

## Placing a new Block into the World
```/lua spell.setBlock("stone")```

## Placing a Bunch of new Blocks into the World
```/lua for i=1,5 do spell.setBlock("stone"); move(FORWARD); end```


