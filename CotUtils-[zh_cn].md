# CotUtils

CotUtils 提供了一些方便的函数快速添加物品、方块！

需要安装Contenttweaker模组

使用CotUtils的脚本的头部应加上`#loader contenttweaker` 指定脚本由CoT加载。

需要`import scripts.grassUtils.CotUtils;`导入。

## 可用方法

```zenscript
addNormalItem(name as string)
addRareItem(name as string, glow as bool, rarityLevel as int)
addFluid(name as string, color as int, temperature as int, viscosity as int, density as int, luminosity as int, isLava as bool)
addBlock(name as string, blockMaterial as BlockMaterial, hardness as float, resistance as float, blockSoundType as SoundType, lightValue as int, gravity as bool, toolClass as string, toolLevel as int)
addCreativeTabAndNormalItem(creativeTabID as string, itemID as string)
getMaterialSystemHelper(id as string) as MaterialSystemHelper
```

## 添加物品

使用`addNormalItem`和`addRareItem`方法。一个用于添加极其普通的物品，一个用于添加可能有附魔光芒、稀有度的普通物品。

`addNormalItem`方法需要一个字符串参数，为所加的物品ID。

`addRareItem`方法需要三个参数，分别为物品ID、该物品是否有附魔光芒，物品稀有度（范围在0~3之间）

```zenscript
CotUtils.addNormalItem("test_item"); // 添加ID为test_item的物品
CotUtils.addRareItem("rare_item", true, 2); // 添加ID为rare_item的物品，有附魔光芒，稀有度为RARE
```

## 添加方块

使用`addBlock`方法，参数分别为：

* 方块ID
* 方块材料
* 方块硬度
* 方块防爆等级
* 方块声音
* 方块亮度
* 方块是否受重力影响
* 挖掘该方块所需的工具
* 挖掘该方块所需挖掘等级

```zenscript
CotUtils.addBlock("test_block", <blockmaterial:rock>, 2.5f, 40, <soundtype:stone>, 0, false, "pickaxe", 1);
```

## 添加流体

使用`addFluid`方法，参数分别为：

* 流体ID

* 流体颜色（RGB模式）

* 流体温度

* 流体黏度

* 流体密度

* 流体亮度

* 流体是否为熔岩（`true`设定为熔岩，`false`设定为水）

添加流体无需为其设定材质！

```zenscript
CotUtils.addFluid("test_fluid", 0xABCDEF, 600, 3000, 3000, 10, true);
```

## 添加创造标签

使用`addCreativeTabAndNormalItem`方法。

需要两个参数分别为创造标签ID和物品ID。将会创建一个物品，并将其作为创建的创造标签的图标。之后用CotUtils添加的物品方块将会放于该创造标签中。

```zenscript
CotUtils.addCreativeTabAndNormalItem("cot", "cot_icon");
```

## 获取材料系统帮手

使用`getMaterialSystemHelper`方法获取一个MaterialSystemHelper对象。

```zenscript
val system = CotUtils.getMaterialSystemHelper("foo");
```
