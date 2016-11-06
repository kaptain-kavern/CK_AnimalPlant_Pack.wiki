# How to mod CK- APP

## remove a wild plant or animal
In this mod, we choose to only use *biomedefs* to set wild animals and plants commonality ratio. This means all you have to do in order to remove an animal or plant from a biome is to : 
- locate the file where the biome is set. *In __Defs/BiomeDefs/__
- in the part of the code relative to the biome choosed you can erase the line for the animal or plant you choosed (or set ratio to `0`) *ex: `<CK_PlantWildCoffea>0.05</CK_PlantWildCoffea>` for wild coffee in Tropical Rainforest biome.*

## remove a cultivable plant
Open the file **Defs/ThingDefs_Plants/Plants_Cultivated_Farm.xml** with a text editor.     
- Locate the part of the code related to the cultivable plants you want to remove. *It should be starting by `<ThingDef ParentName="PlantBase">` or `<ThingDef ParentName="TreeBase">` or something similar*
- Erase all the code related to the plant you want to remove. *Meaning all the lines from `<ThingDef ParentName="xxxxxx">` to the first next`</ThingDef>` included*