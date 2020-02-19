_Current Version: 1.0_

#ENCHANT adds enchantments to an item.

### Syntax
`#ENCHANT item, "enchantment", level, "enchantment2", level2, ...`

**`item`**: (ItemStack) The item to enchant

**`enchantment`**: (String) The name of the enchantment.  A list of available enchantments can be found [**here**](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html)

**`level`**: (positive whole number) The enchantment level.  Not more than 32767.

### Examples

Enchant the player's held item with unbreaking 3
```
#ENCHANT $helditem, "durability", 3
```

Give the player a diamond sword with sharpness 3 and fire aspect
```
sword = item("DIAMOND_SWORD", 1)
#ENCHANT sword, "damage_all", 3, "fire_aspect", 1
#GIVE sword
```