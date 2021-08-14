# RecipeUtils
RecipeUtils provides some easy methods for creating recipes.

Use `import scripts.grassUtils.RecipeUtils;` to import.

## Methods overview
```zenscript
recipeTweak(isShaped as bool, out as IItemStack, input as IIngredient[][]) as int
createSurround(core as IIngredient,surrounded as IIngredient) as IIngredient[][]
createFull3(input as IIngredient) as IIngredient[][]
createFull2(input as IIngredient) as IIngredient[][]
createCross(five as IIngredient, four as IIngredient) as IIngredient[][]
removeAllRecipe(input as IItemStack) as bool
removeAllRecipes(input as IItemStack[]) as bool
getConditions(stack as IItemStack) as ConditionedItemStack
getMetalName(arg as IOreDictEntry) as string // NOT SUGGESTED
getMetalNameNew(ore as IOreDictEntry, partName as string) as string
```

## Specific usage

### recipeTweak
recipeTweak could tweak an item's recipe directly, the first boolean defines whether the tweaked recipe will be shaped.

Returns an int augment, the amount of recipes you have tweaked with recipeTweak method.

```zenscript
RecipeUtils.recipeTweak(true, <extrautils2:user>,[
    [<extrautils2:decorativesolid:3>,<ore:ingotSteel>,<extrautils2:decorativesolid:3>],
    [<ore:ingotSteel>,<minecraft:dropper>,<ore:ingotSteel>],
    [<extrautils2:decorativesolid:3>,<minecraft:blaze_rod>,<extrautils2:decorativesolid:3>]
]);



RecipeUtils.recipeTweak(false, <tinker_io:solidfuel> * 4,
[[<ore:dustAluminum>,<minecraft:gunpowder>,<ore:dustCoal>|<ore:dustCharcoal>,<ore:dustNiter>,<ore:dustBlaze>]]);
```

### Recipe adapted shapes
The `createSurround`、`createFull3`、`createFull2`、`createCross` four method could be used to create a shaped recipe quickly.

For example, `createCross(a,b)` will returns `[[a,b,a],[b,a,b],[a,b,a]]`

```zenscript
// Tweak the iron block recipe to four iron ingots.
RecipeUtils.recipeTweak(true, <minecraft:iron_block>, RecipeUtils.createFull2(<ore:ingotIron>));
```

### Remove recipes
`removeAllRecipe` and `removeAllRecipes` methods are use to delete items(remove all it's recipes and hide the item in JEI). One for a single item, one for a whole array, which will ban all the items in the array.

Both methods will return `true`.

```zenscript
// Ban bedrock.(?)
RecipeUtils.removeAllRecipe(<minecraft:bedrock>);
// Ban command block and command block minecart.(???)
RecipeUtils.removeAllRecipes([<minecraft:command_block>, <minecraft:command_block_minecart>]);
```

### Ore dict structure split
`getMetalNameNew` method will cut the metal name of of an OreDictEntry, could be used in recipe travels based on ore dicts.
```zenscript
RecipeUtils.getMetalNameNew(<ore:ingotIron>, "ingot"); //returns Iron
RecipeUtils.getMetalNameNew(<ore:gearIron>, "ingot"); //returns null
```
