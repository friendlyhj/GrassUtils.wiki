# EventUtils

EventUtils 提供了一些方法，方便写事件的时候使用！

CrT脚本用 `import scripts.grassUtils.EventUtils;` 导入。

CoT脚本用 `import scripts.grassUtils.EventUtilsCot as EventUtils;` 导入。

## 实用方法

目前只提供了两个方法。`getOffset` 方法用于获取将一个 `IBlockPos` 偏移一定坐标后的新`IBlockPos`。 xyz三个参数即为在对应方向的偏移量。 `spawnItem` 方法用于在世界特定坐标处生成一个掉落物，返回是否成功生成。
```zenscript
//CrT脚本
getOffset(pos as IBlockPos, x as int, y as int, z as int) as IBlockPos
spawnItem(world as IWorld, item as IItemStack, pos as IBlockPos) as bool
//CoT脚本
getOffset(pos as BlockPos, x as int, y as int, z as int) as BlockPos
spawnItem(world as IWorld, item as IItemStack, pos as IBlockPos) as bool
```

## 事件片段

**只可在CrT脚本使用！**
```zenscript
enablePlayerDataKeeper()
defaultDataHandler(data as IData, player as IPlayer) as bool
```

调用 `enablePlayerDataKeeper` 方法后将会启用玩家NBT继承器。在玩家重生后会保持其的NBT。

`defaultDataHandle`方法可以把一个NBT数据写入玩家，并设定这个NBT的数据值。若玩家已经有这个NBT，则不会写入。会返回是否已经写入。输入的 `IData` 必须是 `DataMap`，且元素数量为1。建议在玩家登入事件中使用。