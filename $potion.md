*Current version: 1.0*
$potion is a utility for creating potion items
### Syntax
`$potion : type : "effect" : amplifier : duration : "effect2" : amplifier2 : duration2 : ... : color`

**`type`**:  A number between 0 and 3 representing the type of potion you are creating.

|     |                  |
|-----|------------------|
| `0` | normal potion    |
| `1` | splash potion    |
| `2` | lingering potion |
| `3` | tipped arrow     |

**`effect`**: A string representing the potion effect.  A list of availible potion effects can be found [here]()

**`amplifier`**: A whole number representing the strength of the effect. an amplifier of 2 means level II.

**`duration`**: A number representing the duration of the effect in seconds.  This number will be rounded to the nearest ticks at a rate of 20 ticks per second.  *If you are using the `heal` or `harm` effect types (instant healing / instant harming), set this value to 0.05 (1 tick)*  Instant healing/harming applies its effect every tick, so a value of more than one tick will cause the effect to be applied multiple times.

**`color`**: A string 