# Grapher

* [Home](.)

#### Related:
* [XML.Invoke](NQualityOfLife.XML.Invoke)
* [Invoker](NQualityOfLife.Utils.Reflection_.Invoker)

## Usage

### Errors

### Examples



| **First invoke**                          | **Second invoke**                         | **Third invoke**                          |
|-------------------------------------------|-------------------------------------------|-------------------------------------------|
| `Verse.Find=>CurrentMap`                  | `Verse.Map=>Tile`                         | `Verse.GenTemperature:GetTemperatureAtTile`
| `Verse.Find=>CurrentMap`                  | `Verse.Map_windManager`                   | `Verse.WindManager=>WindSpeed`
| `Verse.Find=>CurrentMap`                  | `Verse.Map_wildAnimalSpawner`             | `RimWorld.WildAnimalSpawner=>CurrentTotalAnimalWeight`
| `Verse.Find=>CurrentMap`                  | `Verse.Map_wildAnimalSpawner`             | `RimWorld.WildAnimalSpawner=>DesiredTotalAnimalWeight`
| `Verse.Find=>CurrentMap`                  | `Verse.Map_wildAnimalSpawner`             | `RimWorld.WildAnimalSpawner=>DesiredAnimalDensity`
| `Verse.Find=>CurrentMap`                  | `Verse.Map_mapPawns`                      | `Verse.MapPawns=>AllPawnsSpawnedCount`