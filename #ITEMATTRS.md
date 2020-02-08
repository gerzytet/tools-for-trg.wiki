_Current Version: 1.0_

#ITEMATTRS applies attribute modifiers to an item.
An attribute is a certain property of an entity, such as speed, knockback resistance, and attack speed.
An item attribute modifier will apply a certain attribute when an item is in a certain equipment slot.
For example, +1 armor toughness when worn in the helmet slot.

**Avoid using this executor with tools and armor**
Currently, the executor will clear pre-existing attributes such as attack damage and armor level on tools and armor.  You can add them back manually as modifiers of attributes such as `generic_attack_damage`.  This only applies to attributes that aren't modifiers.  Adding attribute modifiers to tools and armor that already have attribute modifiers will not clear any old ones.
I'll release a new version if I find a way to fix it.

### Syntax
`#ITEMATTRS item, "attribute", modifier, "slot", "attribute2", modifier2, "slot2", ......`

**`item`**: (ItemStack) The item to modify

**`attribute`**: (string) The attribute to change.  Attributes are listed [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/attribute/Attribute.html).

**`slot`**: (string) The equipment slot that the attribute modifier will apply to.  Equipment slots are listed [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/EquipmentSlot.html).  Alternatively, use "all" as the slot to apply the modifier to all slots.

### Examples

Create a shield with +1 armor toughness when held in the offhand slot and -0.02 speed when held in any slot
```
shield = item("SHIELD", 1)
#ITEMATTRS shield, "generic_armor_toughness", 1, "off_hand", "generic_movement_speed", -0.02, "all"
```