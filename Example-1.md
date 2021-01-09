# Task: Let's make Swamp biomes in mid spring a bright lime green, more humid, and warmer than other biomes. 

### Making the file
In order to get started create a file named `SPRING_MID-overrides.json` and put it in the `betterweather/overrides` folder.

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

Your all done!