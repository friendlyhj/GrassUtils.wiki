# EventUtils

EventUtils provides some methods for you when writing events!

Use `import scripts.grassUtils.EventUtils;` to import in CrT scripts.

Use `import scripts.grassUtils.EventUtilsCot as EventUtils;` to import in CoT scripts.

## Practical methods

There are only two provided methods. `getOffset` method is used to obtain a new `IBlockPos` after offsetting an `IBlockPos` by a certain coordinate, the three parameters of xyz are the offset in the corresponding direction. `spawnItem` method is used to spawn a dropped item at a specific coordinate in the world, and returns a Boolean whether it was successfully spawned.
```zenscript
//In CrT
getOffset(pos as IBlockPos, x as int, y as int, z as int) as IBlockPos
spawnItem(world as IWorld, item as IItemStack, pos as IBlockPos) as bool
//In CoT
getOffset(pos as BlockPos, x as int, y as int, z as int) as BlockPos
spawnItem(world as IWorld, item as IItemStack, pos as IBlockPos) as bool
```

## Method pieces

**Only available in CrT scripts!**
```zenscript
enablePlayerDataKeeper()
defaultDataHandler(data as IData, player as IPlayer) as bool
```

Call `enablePlayerDataKeeper` method will enable the Player NBT Keeper, which will keep player's NBT data after they respawned.

`defaultDataHandle` method could write a NBT data in a player, and set the value of this NBT data. If the player already has a same NBT data, then the method won't do anything. The input `IData` must be a `DataMap` with the element amount `1`, it's suggested to use in PlayerLogin Events. Returns a Boolean whether it was successfully written.