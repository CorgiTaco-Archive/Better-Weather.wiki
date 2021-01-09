# What are the override files and what are they used for?
Override files are files found in `betterweather/overrides` in your instance config folder. These override files are used to different elements of your world throughout different seasons, ranging from biome specific colors to crop growth speed for that given sub season. 

# What should the name of these files be if I make my own?
The name of these files should be: `<all caps subseason name>-overrides.json` i.e `SUMMER_MID-overrides.json` or `AUTUMN_END-overrides.json`

# What are the different elements I can change?
There are currently 4 common elements and 8 client side only elements available for override changes.

# So, how does it work and how can I make one?
The structure of the overrides is very flexible, you can filter for specific biomes using a biome's category, name, or even forge's biome dictionary! Checkout the examples below to get a feel for the config

# Examples

[Example 1: Make Swamp biomes in mid spring a bright lime green, more humid, and warmer than other biomes.](https://github.com/CorgiTaco/Better-Weather/wiki/Example-1)

[Example 2: Make Biomes in Forge's DRY Biome Dictionary Tag dryer, yellower, and slow down the rate at which crops grow, but increase the speed at which sugarcane grows in biomes within this tag.](https://github.com/CorgiTaco/Better-Weather/wiki/Example-2)