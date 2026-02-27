## Supported recipes types
These are the names of the functions you can use in MineTweaker scripts.

**IItemStack** is a item/block name: `<modName:itemName:meta>` ex. <minecraft:diamond>

**IIngredient** is a oredictionary entry: `<ore:oreName>` ex. <ore:ingotIron>

**ILiquidStack** is a fluid name: `<liquid:fluidName:amount>` ex. <liquid:molten_copper>

### Knapping

Types
- mods.primal.registerKnappingType(String name, IItemStack item)
- mods.primal.registerKnappingType(String name, IItemStack item, boolean needsKnife)
- mods.primal.registerKnappingType(String name, IItemStack item, boolean needsKnife, String sound, float pitch)

Recipes
- mods.primal.addKnappingRecipe(String type, IItemStack output, String... rows)
- mods.primal.removeKnappingRecipe(String type, IItemStack output, String... rows)

### Campfire

- mods.primal.addCampfireRecipe(IItemStack output, IIngredient input)
- mods.primal.removeCampfireRecipe(IItemStack output, IIngredient input)

### Quern

- mods.primal.addQuernRecipe(IItemStack output, IIngredient input)
- mods.primal.removeQuernRecipe(IItemStack output, IIngredient input)

### Chopping Log

- mods.primal.addChoppingLogRecipe(IItemStack output, IIngredient input)
- mods.primal.removeChoppingLogRecipe(IItemStack output, IIngredient input)

### Pit Kiln

- mods.primal.addPitKilnRecipe(IItemStack output, IIngredient input)
- mods.primal.removePitKilnRecipe(IItemStack output, IIngredient input)

### Tanning

- mods.primal.addTanningRecipe(IItemStack output, IIngredient input)
- mods.primal.removeTanningRecipe(IItemStack output, IIngredient input)

### Barrel
- mods.primal.addBarrelRecipe(IItemStack output, ILiquidStack outputLiquid, IItemStack input, ILiquidStack inputLiquid)
- mods.primal.addBarrelRecipe(IItemStack output, ILiquidStack outputLiquid, IItemStack input, ILiquidStack inputLiquid, int processingTime)

- mods.primal.removeBarrelRecipe(IItemStack output, ILiquidStack outputLiquid, IItemStack input, ILiquidStack inputLiquid)
- mods.primal.removeBarrelRecipe(IItemStack output, ILiquidStack outputLiquid, IItemStack input, ILiquidStack inputLiquid, int processingTime)