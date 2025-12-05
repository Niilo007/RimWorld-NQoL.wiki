# Grapher

* [Home](.)

#### Related:
* [XML.Invoke](NQualityOfLife.XML.Invoke)
* [Invoker](NQualityOfLife.Utils.Reflection_.Invoker)

--------------------------------------------

## Usage

![Grapher input fields.](https://media.discordapp.net/attachments/632790371256238120/1348446797894254704/image.png?ex=67dcad71&is=67db5bf1&hm=c4c1388e646682a47f3d3d4b10be4c666cd909f513814f83e0fff8171d3164ea&=&format=webp&quality=lossless)

![Input demo 2](https://media.discordapp.net/attachments/632790371256238120/1348442235997524059/image.png?ex=67dca931&is=67db57b1&hm=4e7d8df1223f67c0a85f244478b60b85981c4c339e6be02a4f1c24d6d5d56ce5&=&format=webp&quality=lossless)

![Grapher error.](https://media.discordapp.net/attachments/632790371256238120/1348443743606280292/image.png?ex=67dcaa99&is=67db5919&hm=3a5def3d4997cb62d3d217076432debe17be590a2b2de7da38e8d2ad8e070537&=&format=webp&quality=lossless)

![Grapher demonstration.](https://media.discordapp.net/attachments/632790371256238120/1349943656865337395/image.png?ex=67dcd980&is=67db8800&hm=e65e860bcbf3c93448d7b52d74c43ae3084187f362458585f2e4ed9ed3899364&=&format=webp&quality=lossless)

![Grapher demo 2](https://media.discordapp.net/attachments/632790371256238120/1348888765866704957/image.png?ex=67dcf78e&is=67dba60e&hm=9f82990f8c660c3292a50821649b6626e2711593de6768b951c6c007613939b3&=&format=webp&quality=lossless)

![Grapher demo 3](https://media.discordapp.net/attachments/632790371256238120/1348888445006647296/image.png?ex=67dcf742&is=67dba5c2&hm=e37dfe60bdb0f24f6702d9abc5a4f5151815aa63d4c070adc7a54b0f15f27e32&=&format=webp&quality=lossless)

![Early version of the grapher tool.](https://media.discordapp.net/attachments/270668468045479936/1340868543352406139/image.png?ex=67dccb24&is=67db79a4&hm=8b475e2ef04a832e31cc203bc902ffe1951670f9e29792d3fefcc20024fb120c&=&format=webp&quality=lossless)

--------------------------------------------

### Errors

--------------------------------------------

### Examples


| **First invoke**                          | **Second invoke**                         | **Third invoke**                          |
|-------------------------------------------|-------------------------------------------|-------------------------------------------|
| `Verse.Find=>CurrentMap`                  | `Verse.Map=>Tile`                         | `Verse.GenTemperature:GetTemperatureAtTile`
| `Verse.Find=>CurrentMap`                  | `Verse.Map_windManager`                   | `Verse.WindManager=>WindSpeed`
| `Verse.Find=>CurrentMap`                  | `Verse.Map_wildAnimalSpawner`             | `RimWorld.WildAnimalSpawner=>CurrentTotalAnimalWeight`
| `Verse.Find=>CurrentMap`                  | `Verse.Map_wildAnimalSpawner`             | `RimWorld.WildAnimalSpawner=>DesiredTotalAnimalWeight`
| `Verse.Find=>CurrentMap`                  | `Verse.Map_wildAnimalSpawner`             | `RimWorld.WildAnimalSpawner=>DesiredAnimalDensity`
| `Verse.Find=>CurrentMap`                  | `Verse.Map_mapPawns`                      | `Verse.MapPawns=>AllPawnsSpawnedCount`
| `RimWorld.Fire_fireCount`                 |                                           | 

--------------------------------------------

## Known Overlapping Mods
> Please note that overlapping mods are not necessarily incompatible.
* N/A

--------------------------------------------