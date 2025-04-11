# World Project
* [Home](.)
#### Related:

--------------------------------------------------------------------

```mermaid
mindmap
  root((World Project))
    Resource System
      Trade
        Road Building
    Population System
      Population
    War Stuff
      Battle Sim
```

--------------------------------------------------------------------

```mermaid
flowchart TB
  FoodResource --Consumed By--> Population
  Population --Produces--> RawMaterials 
  RawMaterials --Produced By--> Population 
  RawMaterials --Used To Build--> Roads
  RawMaterials --Used To Build--> UrbanTiles 
  UrbanTiles --Increases--> PopCap
  PopCap --Used To Calculate--> PopDensity
  Population --Used To Calculate--> PopDensity
  PopGrowth --Increased By--> Population 
  PopGrowth --Increased By--> PopCap
  PopGrowth --Decreased By--> PopDensity
  PopDensity --Calculated From--> PopCap
  PopDensity --Calculated From--> Population
  FarmTiles --Produces--> FoodResource
  Population --Consumes--> FoodResource
```

--------------------------------------------------------------------