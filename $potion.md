*Current version: 1.0*

$potion is a utility for creating potion items
The resulting potion will be an "Uncraftable potion" (rename it with #SETITEMNAME if you don't want that)

### Syntax
`$potion : type : "effect" : amplifier : duration : "effect2" : amplifier2 : duration2 : ... : color(optional)`

***

**`type`**: (string) The type of potion you are creating.

|     |                  |
|-----|------------------|
| `"normal"` | normal potion    |
| `"splash"` | splash potion    |
| `"lingering"` | lingering potion |
| `"tipped"` | tipped arrow     |

**`effect`**: (string) The potion effect.  A list of availible potion effects can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html)

**`amplifier`**: (positive whole number) The strength of the effect. an amplifier of 2 means level II.

**`duration`**: (positive number) The duration of the effect in seconds.  This number will be rounded to the nearest ticks at a rate of 20 ticks per second.  *If you are using the `heal` or `harm` effect types (instant healing / instant harming), set this value to 0.05 (1 tick)*.  Instant healing/harming applies its effect every tick, so a value of more than one tick will cause the effect to be applied multiple times.

**`color`**: (Color) A color object.  see [$color](https://github.com/gerzytet/tools-for-trg/wiki/%24color) for more details

### Examples

Create a lingering potion with no effects: 
`$potion:"lingering"`

Create a purple potion with speed 2 for 30 seconds: 
`$potion:"normal":"speed":2:30:$color:"purple"`

Give the player a stack of black tipped arrows with wither 1 for 5 seconds and instant harming 2: 
```
arrow = $potion:"tipped":"wither":1:5:"harm":2:0.05:$color:"black"
arrow.setAmount(64)
#GIVE arrow
```

Create a green splash potion of nausea 1 for 10 ticks:
`$potion:"splash":"confusion":1:0.5:$color:"green"`