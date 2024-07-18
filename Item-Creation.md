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

You can also create and Item Spawn Egg from a given Entity Type by using the method **ItemCreator.ofEgg(EntityType)**

Example:
```java
ItemStack zombieEgg = ItemCreator.ofEgg(EntityType.ZOMBIE).name("&2Zombie").make()
```

## Potion Creation
Here you will find how to create Custom Potion based on ItemCreator

***
You can create a custom potion as following:

```java
PotionItemCreator item = new PotionItemCreator(ItemCreator.of(Material.POTION)); // Create a new Potion Item Creator

// You can set display name, lore and even more attribute in the ItemCreator you pass in the constructor.
// TIP: First create a ItemCreator with all the attribute you need (ex. name, lore, CustomModelData...) then pass that ItemCreator in the constructor of the PotionItemCreator and now edit all the things related to the potion

item.splash() // Set the potion to a splash potion
item.lingering() // Set the potion to a lingering potion

item.addPotionEffect(new PotionEffect(PotionEffectType.SPEED, 20 * 30, 1)) // Add Speed 2 for 30 seconds to the potion

ItemStack finalItem = item.make(); // Convert the PotionItemCreator in an actual ItemStack
item.give(player); // Give the item to the given player
```

**Note**: You can also use the static method **PotionItemCreator.of(ItemCreator)** to start a potion creation!