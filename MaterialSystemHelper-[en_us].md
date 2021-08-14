# MaterialSystemHelper
MaterialSystemHelper provides some methods for easily use of the MaterialSystem that ContentTweaker exposed.

Requires ContentTweaker to be installed.

All the scripts using MaterialSystemHelper should have the preprocessor `#loader contenttweaker` in the header, in order to definite the script to be initialize by CoT.

Use `import scripts.grassUtils.classes.MaterialSystemHelper;` to import.

## Methods overview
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

## Specific usage

### getLogID
Get MaterialSystemHelper's Logger, an internal method, not suggested to use.

### registerMaterial
Register a material, input the registry name and the color, returns CoT's ``Material`` type.
```zenscript
registerMaterial("grass", 0X30FFDC); // Register a material with the registry name "grass" and color "0X30FFDC".
```

### hasMaterial
Check whether the material is registered by the registry name, returns a Boolean.
```zenscript
hasMaterial("grass"); // true
hasMaterial("curry"); // false
```

### getMaterial
Get the material by it's registry name, returns CoT's ``Material`` type.
```zenscript
getMaterial("grass");
```

### getAllMaterials
Get all the registered materials and their registry names, returns a ``Material[string]`` array.
```zenscript
val allMaterialsAndNames as Material[string] = getAllMaterials();
```

### addMaterial
Add a material with registry name, returns CoT's ``Material`` type.
```zenscript
addMaterial("grass");
```

### addPart
Add a material with part ID, returns the part ID with ``string`` type.
```zenscript
addMaterial("root");
```

### registerNormalPart
Register a normal part, input part's registry name, part type and whether the part has an overlay.

For more infomation about part type, Check the  [ContentTweaker Document](https://docs.blamejared.com/1.12/en/Mods/ContentTweaker/Materials/Parts/Part/).
```zenscript
registerNormalPart("leaf", "shard", true);
```

### registerSpecialPart
Unfinished, prints a warning log when it's called.

### getPart
Get the part by it's registry name, returns CoT's ``Part`` type.
```zenscript
getPart("leaf");
```

### getAllParts
Get all the registered parts and their registry names, returns a ``Part[string]`` array.
```zenscript
val allPartsAndNames as Part[string] = getAllParts();
```

### registerMaterialPart
Register a part for a material by their registry names.
```zenscript
registerMaterialPart("grass", "leaf");
```

### registerMaterialPartsByPart
Register a MaterialPart by part ID.
```zenscript
registerMaterialPartsByPart("leaf");
```

### registerMaterialPartsByMaterial
Register a MaterialPart by material ID.
```zenscript
registerMaterialPartsByMaterial("grass");
```

### registerAllMaterialParts
Register all the registered parts for all the registered materials.
```zenscript
registerAllMaterialParts();
```
