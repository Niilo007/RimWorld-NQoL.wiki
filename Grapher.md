# Grapher

* [Home](.)

#### Related:
* [XML.Invoke](NQualityOfLife.XML.Invoke)
* [Invoker](NQualityOfLife.Utils.Reflection_.Invoker)

## Usage

![Grapher demonstration.](https://media.discordapp.net/attachments/632790371256238120/1349943656865337395/image.png?ex=67dcd980&is=67db8800&hm=e65e860bcbf3c93448d7b52d74c43ae3084187f362458585f2e4ed9ed3899364&=&format=webp&quality=lossless)

![Grapher demo 2](https://media.discordapp.net/attachments/632790371256238120/1348888765866704957/image.png?ex=67dcf78e&is=67dba60e&hm=9f82990f8c660c3292a50821649b6626e2711593de6768b951c6c007613939b3&=&format=webp&quality=lossless)

![Grapher demo 3](https://media.discordapp.net/attachments/632790371256238120/1348888445006647296/image.png?ex=67dcf742&is=67dba5c2&hm=e37dfe60bdb0f24f6702d9abc5a4f5151815aa63d4c070adc7a54b0f15f27e32&=&format=webp&quality=lossless)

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