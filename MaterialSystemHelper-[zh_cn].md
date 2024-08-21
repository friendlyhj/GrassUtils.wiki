# MaterialSystemHelper
MaterialSystemHelper 提供了一些便于使用 ContentTweaker 暴露的材料系统的方法。

需要安装 ContentTweaker 模组

使用 MaterialSystemHelper 的脚本的头部应加上 `#loader contenttweaker` 指定脚本由CoT加载。

需要`import scripts.grassUtils.classes.MaterialSystemHelper;`导入。

使用 `CotUtils.getMaterialSystemHelper` 方法获得一个 MaterialSystemHelper。[CotUtils](https://github.com/friendlyhj/GrassUtils/wiki/CotUtils-%5Bzh_cn%5D)

## 方法列表
```zenscript
getLogID() as string
registerMaterial(name as string, color as int) as Material
hasMaterial(key as string) as bool
getMaterial(key as string) as Material
getAllMaterials() as Material[string]
addMaterial(key as string) as Material
addPart(partID as string) as string
registerNormalPart(name as string, type as string, hasOverlay as bool) as Part
registerSpecialPart(name as string, hasOverlay as bool, fx as RegisterMaterialPart) as Part
getPart(key as string) as Part
getAllParts() as Part[string]
registerMaterialPart(materialID as string, partID as string)
registerMaterialPartsByPart(partID as string)
registerMaterialPartsByMaterial(materialID as string)
registerAllMaterialParts()
```

## 具体用法

### getLogID
获取 MaterialSystemHelper 的 Logger，内部方法，不建议调用。

### registerMaterial
注册一种材料，输入注册名和颜色两个参数，返回 CoT 的 ``Material`` 类型。
```zenscript
registerMaterial("grass", 0x30FFDC); // 注册一个注册名为 grass，颜色为 0x30FFDC 的材料。
```

### hasMaterial
检查所给注册名有无已注册的对应材料，返回 ``Boolean``。
```zenscript
hasMaterial("grass"); // true
hasMaterial("curry"); // false
```

### getMaterial
获取所给注册名对应的材料，返回 CoT 的 ``Material`` 类型。
```zenscript
getMaterial("grass");
```

### getAllMaterials
获取所有已注册材料和对应注册名，返回 ``Material[string]`` 数组。
```zenscript
val allMaterialsAndNames as Material[string] = getAllMaterials();
```

### addMaterial
通过所给关键字添加一种材料，返回 CoT 的 ``Material`` 类型。
```zenscript
addMaterial("grass");
```

### addPart
通过所给部件 ID 添加一种部件，返回 ``string`` 格式的部件 ID。
```zenscript
addPart("root");
```

### registerNormalPart
注册一个普通部件，依次输入部件名称，部件类型和部件是否有覆盖层，返回 CoT 的 ``Part`` 类型。

有关部件类型，详见 [ContentTweaker文档](https://docs.blamejared.com/1.12/en/Mods/ContentTweaker/Materials/Parts/Part/)。
```zenscript
registerNormalPart("leaf", "shard", true);
```

### registerSpecialPart
未完成，调用会打印警告日志。

### getPart
获取所给注册名对应的材料，返回 CoT 的 ``Part`` 类型。
```zenscript
getPart("leaf");
```

### getAllParts
获取所有已注册材料和对应注册名，返回 ``Part[string]`` 数组。
```zenscript
val allPartsAndNames as Part[string] = getAllParts();
```

### registerMaterialPart
为指定材料注册名对应的材料注册指定部件注册名对应的部件。
```zenscript
registerMaterialPart("grass", "leaf");
```

### registerMaterialPartsByPart
通过所给部件 ID 注册一种材料部件。
```zenscript
registerMaterialPartsByPart("leaf");
```

### registerMaterialPartsByMaterial
通过所给材料 ID 注册一种材料部件。
```zenscript
registerMaterialPartsByMaterial("grass");
```

### registerAllMaterialParts
为所有已注册材料注册所有已注册部件。
```zenscript
registerAllMaterialParts();
```
