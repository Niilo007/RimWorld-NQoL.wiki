# World Project
* [Home](.)
#### Related:
* [FactionExtensions](NQualityOfLife.World.FactionExtensions)
* [FactionRelationUtility](NQualityOfLife.World.FactionRelationUtility)

--------------------------------------------------------------------

## 🤝 Faction Relations System


```xml
<li Class="NQualityOfLife.World.FactionExtensions" Inherit="False" MayRequireAnyOf="Niilo007.NiilosQoL,Niilo007.NiilosQoL.Dev">
    <allowDiplomacy>true</allowDiplomacy>
</li>
```

--------------------------------------------------------------------

## 🧑‍🌾 Population System

### Population Growth Logic

```csharp
public static float GetCurrentPopulationGrowthRatePerDay(float localStaticGrowthRate, float biomePopulationCap, float currentPopulation, Factor localFertility, Ratio populationDensityRatio)
{
    float logisticGrowth = biomePopulationCap * currentPopulation * (1f - populationDensityRatio);
    return localStaticGrowthRate * logisticGrowth * localFertility;
}
```

---------------------------------------------------------------------------------

## 🌾 Food Resource System

### Plan:
* Food is produced by Farm files and consumed by the Population. Lack of food causes population stagnation or loss.
* Foo resources can be transferred with [roads](World-Project#-Roads).

------------------------------------------------------------------------------

### 🌱 Fertility
```csharp
private Factor UpdateCachedFertility()
{
    localFertilityCached = myTileId.LocalFertility(Session.Instance.World!.grid) * 0.14285f;
    return localFertilityCached;
}
```

```csharp
public static Factor LocalFertility(this int tile, WorldGrid? worldGrid = null, int radius = 6)
{
    if (tile < 0) { Utils.Log.Error_InvalidInput_WithReason(nameof(tile), $"({tile.AsParam(nameof(tile))}, {worldGrid.AsParam()})", "has an invalid tile id!"); return Factor.Invalid; }
    else { if (Session.Instance?.World == null || TileCount <= -1 || (worldGrid != null && Session.Instance!.World!.grid != worldGrid)) { Session.NewSession.World = Find.World; } }
    List<int> relevantTiles = Tile_.GetTilesInRadius(tile, radius, out int count, Session.Instance!.World!.grid); //RelevantTiles(tile, radius, out int count); // new List<int>(); //tile.NeighbouringTiles(WorldGrid);
    //int nC = n.Count;
    Factor totalFertility = 0f; // tile.TileFertilityFactor(WorldGrid);
    for (int i = 0; i < count; i++)
    {
        totalFertility += relevantTiles[i].TileFertilityFactor(Session.Instance!.World!.grid);
    }
    return Utils.Math.Clamp(totalFertility, 1f, 999f);
}
```

```csharp
public static Factor TileFertilityFactor(this int tile, WorldGrid? worldGrid = null)
{
    if (tile < 0) { Utils.Log.Error_InvalidInput_WithReason(tile.AsParam(nameof(tile)), $"({tile.AsParam(nameof(tile))}, {worldGrid.AsParam(nameof(worldGrid))})", "has an invalid tile id!"); return Factor.Invalid; }
    else { if (Session.Instance?.World == null || TileCount <= -1) { Session.NewSession.World = Find.World; } }
    return Session.Instance!.World!.grid.tiles[tile].TileFertilityFactor(tile);
}
```

------------------------------------------------------------------------------

## 💥 War

------------------------------------------------------------------------------

### 🏹 Battle Simulation

```csharp
bool attackerVictory = DoBattleSim
(
    attackers: population * 0.5f,
    attackerTechLevel: myFaction!.def.techLevel,
    attackerCasualties: out float attackerCasualties,
    battleGoal: out battleGoal,
    defenders: theirComp!.population,
    defenderTechLevel: theirFaction.def.techLevel,
    defenderCasualties: out float defenderCasualties,
    hilliness: battleFieldTile.hilliness,
    attackSuccessChance: out _,
    attackerFaction: myFaction,
    defenderFaction: theirFaction,
    biome: battleFieldTile.biome,
    defenderComp: theirComp
);
```

------------------------------------------------------------------------------

## 🏭🦺 Development System

------------------------------------------------------------------------------

### ⛺🌃 Tiles

Tiles can become war torn when the settlement is attacked.

```csharp
public static bool MakeWarTornAround(this Tile tile, int tileId, WorldGrid? worldGrid = null)
{
}
```

* Implemented Tiles:
  * Urban
  * Farm land
* Planned:
  * Mining tile / site

---------------------------------------

#### 🌃 Urban Tile

* Urban tiles increase the population capacity of the settlement.
* Urban tiles provide [defense buffs in battle](World-Project#-Battle-Simulation).
* Urban tiles are less fertile than natural terrain or [farm land](World-Project#-Farm-Land-Tile)

```xml
<li Class="NQualityOfLife.World.FactionExtensions" Inherit="False" MayRequireAnyOf="Niilo007.NiilosQoL,Niilo007.NiilosQoL.Dev">
    <canDevelop>true</canDevelop>
    <canUrbanize>true</canUrbanize>
</li>
```

---------------------------------------

#### ⛺ Farm Land Tile
* Farm tiles have high [fertility]().

```xml
<li Class="NQualityOfLife.World.FactionExtensions" Inherit="False" MayRequireAnyOf="Niilo007.NiilosQoL,Niilo007.NiilosQoL.Dev">
    <canDevelop>true</canDevelop>
    <canFarm>true</canFarm>
</li>
```

---------------------------------------

### 🚧 Roads
* Settlements can transfer resources to connected settlements.
* Planned:
  * The tier of the road affects transfer efficiency.

```xml
<li Class="NQualityOfLife.World.FactionExtensions" Inherit="False" MayRequireAnyOf="Niilo007.NiilosQoL,Niilo007.NiilosQoL.Dev">
    <canDevelop>true</canDevelop>
    <canBuildRoads>true</canBuildRoads>
</li>
```

---------------------------------------

### 🧭⛺ New Settlements

```xml
<li Class="NQualityOfLife.World.FactionExtensions" Inherit="False" MayRequireAnyOf="Niilo007.NiilosQoL,Niilo007.NiilosQoL.Dev">
    <canDevelop>true</canDevelop>
    <specialFactionModifiers>CanBuildNewSettlements</specialFactionModifiers>
</li>
```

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