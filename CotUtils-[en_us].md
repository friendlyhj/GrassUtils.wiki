# CotUtils

CotUtils provides some easy quick functions for adding items and blocks with ContentTweaker!

Requires ContentTweaker to be installed.

All the scripts using CotUtils should have the preprocessor `#loader contenttweaker` in the header, in order to definite the script to be initialize by CoT.

Use `import scripts.grassUtils.CotUtils;` to import the package.

## Available methods

```zenscript
addNormalItem(name as string)
addRareItem(name as string, glow as bool, rarityLevel as int)
addFluid(name as string, color as int, temperature as int, viscosity as int, density as int, luminosity as int, isLava as bool)
addBlock(name as string, blockMaterial as BlockMaterial, hardness as float, resistance as float, blockSoundType as SoundType, lightValue as int, gravity as bool, toolClass as string, toolLevel as int)
addCreativeTabAndNormalItem(creativeTabID as string, itemID as string)
getMaterialSystemHelper(id as string) as MaterialSystemHelper
```

## Add an item

Use `addNormalItem` or `addRareItem` method to add an item。The first one will add a extremely basic item with all default parameters, the other one will add a item that have non-default enchant glory or rarity.

`addNormalItem` requires a string parameter, for the item's ID.

`addRareItem` requires three parameters, they are, respectively item's ID, whether the item should have enchant glory, the item's rarity(between 0~3).

```zenscript
CotUtils.addNormalItem("test_item"); // add an item with ID test_item
CotUtils.addRareItem("rare_item", true, 2); // add an item with ID rare_item, with enchant glory, and it's ratiry is RARE.
```

## Add a block

While using `addBlock` method, you need to input the following parameters:

* block's ID
* block's material
* block's hardness
* block's resistance
* block's sound type
* block's luminosity
* whether the block will be affect by gravity
* the required tool class for mining the block
* the required mining level for mining the block

```zenscript
CotUtils.addBlock("test_block", <blockmaterial:rock>, 2.5f, 40, <soundtype:stone>, 0, false, "pickaxe", 1);
```

## Add a fluid

While using `addFluid` method, you need to input the following parameters:

* the fluid's ID

* the fluid's color (in RGB format)

* the fluid's color

* the fluid's viscosity

* the fluid's density

* the fluid's luminosity

* whether the fluid is like lava(will it burn creatures)

You don't need texture for a liquid!

```zenscript
CotUtils.addFluid("test_fluid", 0xABCDEF, 600, 3000, 3000, 10, true);
```

## Add a creative tab

Use the `addCreativeTabAndNormalItem` method.

You need two parameters, one for the tab's ID, one for an item's ID will create an item that will be the icon of this tab. All the items and blocks you add with Cotutils will be automatically added into this tab.

```zenscript
CotUtils.addCreativeTabAndNormalItem("cot", "cot_icon");
```

## Get the MaterialSystemHelper

Use the `getMaterialSystemHelper` method to get a MaterialSystemHelper object.

```zenscript
val system = CotUtils.getMaterialSystemHelper("foo");
```
