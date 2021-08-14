# GrassUtils

GrassUtils有一些基本方法。

CrT脚本用 `import scripts.grassUtils.GrassUtils;` 导入。

CoT脚本用 `import scripts.grassUtils.GrassUtilsCot as GrassUtils;` 导入。

## 打印已修改配方数量

**只可在CrT脚本使用！** 可以在日志中显示你已经用RecipeUtils修改的配方数量。

```zenscript
GrassUtils.loggerRecipes();
```

## i18n工具

```zenscript
i18n(key as string) as string
i18nValued(key as string, values as string[]) as string
```

`i18n` 方法可以返回对应所给key的语言文件条目。与 `game.localize` 方法相同。
```zenscript
GrassUtils.i18n("item.minecraft.iron_ingot.name"); // 返回 "铁锭"
```

`i18nValued` 方法适用于含有 `%s` 的语言文件条目。会依次把 `values` 参数的元素替换 `%s`。 `values` 数组的元素数量应当与 `%s` 的数量相同。
```zenscript
game.setLocalization("test.lang.key", "你是%s和%s");
GrassUtils.i18nValued("test.lang.key", ["dalao", "julao"]); //返回 "你是dalao和julao"
``` 

## 获取数学常数

可用 `GrassUtils.pi` 和 `GrassUtils.e` 获取圆周率和自然常数。