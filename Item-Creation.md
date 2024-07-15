## Item Creation
Here you will find how to use Basic's ItemCreator

***
You can create a custom item as following:

```java
ItemCreator item = new ItemCreator(Material.DIAMOND_SWORD); // Create a new ItemCreator of a Diamond Sword
item.setName(ChatColor.RED + "Fire Diamond Sword"); // Set the display name of the item
item.addEnchant(Enchantment.FIRE_ASPECT, 5); // Add Fire Aspect 5 to the item
item.setLore("", "This sword deals a lot of Fire Damage!", "You'd better watch out!"); // Set the lore of the item, every string is a different line
item.setCustomModelData(4); // Set the Custom Model Data to 4
item.setUnbreakable(true); // Make it unbreakable
ItemStack finalItem = item.make(); // Convert the ItemCreator in an actual ItemStack
item.give(player); // Give the item to the given player
```

**Note**: All the listed methods return an *ItemCreator* object, so you can just write them like the following:

```java
ItemStack finalItem = new ItemCreator(Material.DIAMOND_SWORD)
    .setName(ChatColor.RED + "Fire Diamond Sword")
    .addEnchant(Enchantment.FIRE_ASPECT, 5)
    .setLore("", "This sword deals a lot of Fire Damage!", "You'd better watch out!")
    .setCustomModelData(4)
    .setUnbreakable(true)
    .make();
```

**Note**: Those are NOT all the avaible methods for ItemCreator!

**Note**: You can also use the static method **ItemCreator.of(Material)** to start an item creation!
