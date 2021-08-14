# GrassUtils

GrassUtils got some basic methods.

Use `import scripts.grassUtils.GrassUtils;` to import in CrT scripts.

Use `import scripts.grassUtils.GrassUtilsCot as GrassUtils;` to import in CoT scripts.

## Print the amount of tweaked recipes

**Only available in CrT scripts!**

This method will print the amount of recipes that you have tweaked with RecipeUtils in the `crafttweaker.log`.

```zenscript
GrassUtils.loggerRecipes();
```

## i18n tool

```zenscript
i18n(key as string) as string
i18nValued(key as string, values as string[]) as string
```

`i18n` method will return the content of provided language key, same as `game.localize` method.
```zenscript
GrassUtils.i18n("item.minecraft.iron_ingot.name"); // Returns "Iron Ingot"
```

`i18nValued` is suitable for all the language file entry with `%` in them. It will exchange the `values` with all the `%s` one by one. The entries amount in `values` array and `%s` array should be the same.
```zenscript
game.setLocalization("test.lang.key", "You have an %s and a %s.");
GrassUtils.i18nValued("test.lang.key", ["apple", "pear"]); // Returns "You have an apple and a pear."
``` 

## Get mathematical constants

Use `GrassUtils.pi` or `GrassUtils.e` to get the pi and natural constant.