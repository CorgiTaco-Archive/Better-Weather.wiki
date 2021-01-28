## Filterable keys 

### `"category/CATEGORYNAME"`
- Allowed category names: NONE, TAIGA, EXTREME_HILLS, JUNGLE, MESA, PLAINS, SAVANNA, ICY, THEEND, BEACH, FOREST, OCEAN, DESERT, RIVER, SWAMP, MUSHROOM. NETHER
- Example: `"category/SWAMP": {`

### `"forge/DICTIONARYTYPE"`
- Allowed values: https://github.com/MinecraftForge/MinecraftForge/blob/1.16.x/src/main/java/net/minecraftforge/common/BiomeDictionary.java & custom ones
- Example: `"forge/DRY": {`

### `"biome/<biomeid>"`
- Example: `"biome/minecraft:desert": {`



## Common Values within filterable keys

### `"tempModifier"`
- Return type double/decimal.
- Example: `"tempModifier": 0.5`

### `"humidityModifier"` 
- Return type: double/decimal.
- Example: `"humidityModifier": 0.4`

### `"cropOverrides"`
-Return type: String Double map
-Example: 

```
"cropOverrides": {
   "minecraft:carrots": 4.0,
   "minecraft:potato": 1.5
   }
```