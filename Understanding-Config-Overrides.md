# What are the override files and what are they used for?
Override files are files found in `betterweather/overrides` in your instance config folder. These override files are used to different elements of your world throughout different seasons, ranging from biome specific colors to crop growth speed for that given sub season. 

# What should the name of these files be if I make my own?
The name of these files should be: `<all caps subseason name>-overrides.json` i.e `SUMMER_MID-overrides.json` or `AUTUMN_END-overrides.json`

# What are the different elements I can change?
There are currently 4 common elements and 8 client side only elements available for override changes.

# So, how does it work and how can I make one?
The structure of the overrides is very flexible, you can filter for specific biomes using a biome's category, name, or even forge's biome dictionary!
 
[Example: Make Swamp biomes in mid spring a bright lime green, more humid, and warmer than other biomes.](https://github.com/CorgiTaco/Better-Weather/wiki/Example-1)
Task 2: Biomes in Forge's `DRY` Biome Dictionary Tag dryer, yellower, and slow down the rate at which crops grow, but increase the speed at which sugarcane grows in biomes within this tag.

### 1. Making the file
In order to get started create a file named `SPRING_MID-overrides.json` and put it in the `betterweather/overrides` folder.

### Task 1
Begin with adding a bracket pair:
```
{

  
  
}
```
Now specify that we'll be using the biome category filter and specifying swamp as our desired category and another pair of brackets.
```
{
  "category/SWAMP": {


  }
}
```
Now add "client" with another pair of open brackets
```
{
  "category/SWAMP": {
    "client": {
      
    }
  }
}
```
Now add the "targetFoliageHexColor" & "targetGrassHexColor" string properties in the "client" property brackets and assign the specified hex value: "00FF00".
```
{
  "category/SWAMP": {
    "client": {
      "targetFoliageHexColor": "00FF00",
      "targetGrassHexColor": "00FF00"
    }
  }
}
```
Now I'd suggest reloading your client side configs by using `F4+R` to apply changes.

Next we'll do the common values, in this case humidity & temp modification. Outside the "client" brackets, add a comma and add the following two double properties "tempModifier" & "humidityModifier" and assign 0.4 as the value for these. 
```
{
  "category/SWAMP": {
    "client": {
      "targetFoliageHexColor": "00FF00",
      "targetGrassHexColor": "00FF00"
    },
    "tempModifier": 0.4,
    "humidityModifier": 0.4
  }
}
```
Now run the command `/betterweather reload` to apply the biome temp & humidity changes.

That is task 1 complete, on to task 2!

