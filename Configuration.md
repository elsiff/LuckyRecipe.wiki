You can add your features by writing .yml file in LuckyRecipe/recipes folder.

```
Internal_Recipe_Name_Here:
  recipe:
    id: "minecraft:leather_helmet"
    amount: 1
    durability: 0
  result-list:
    Internal_Result_Name_Here:
      chance: 10
      id: "minecraft:leather_helmet"
      amount: 1
      durability: 0
      display-name: "&cDisplay Name Here"
      lore:
      - "&7A line of the lore here"
      enchantments:
      - "minecraft:silk_touch|1"
      - "minecraft:sharpness|5"
      hide-flags:
      - "hide_enchants"
      color: "#FFFFFF"
    ...
...
```

### Internal_Recipe_Name_Here

Internal name of the recipe. There can't be the same name in one file.

### recipe

Original result of the recipe.

### id

ID Value of the result item. Visit http://minecraft.gamepedia.com/Data_values#Block_IDs

### amount

Amount of the result item.

### durability

Data value of the result item. Default value id '0'.

### result-list

List of the new result items.

### Internal_Result_Name_Here

Internal name of the result. There can't be the same name in one recipe.

### chance

Percentage of the odds of result appearing. The format of this value is double.  
You should make the sum of the chance of your new results be by 100.

### id

ID Value of the result item. Visit http://minecraft.gamepedia.com/Data_values#Block_IDs

### amount

Amount of the result item.

### durability

Data value of the result item. Default value is '0'.

### display-name

Display name of the result item. This value isn't always required.

### lore

Lore of the result item. This value isn't always required.

### enchantments

List of the enchantments. The format is `"enchantment_name|level"`.  
For the ID list of enchantments, visit http://minecraft.gamepedia.com/Data_values#Enchantment_IDs  
This value isn't always required.

### hide-flags

List of the flags that hide some attributes of the item.  
For the ID list of flags, visit https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html  
This value isn't always required.

### color

Hex code of the leather armor's color.  
This value isn't always required.