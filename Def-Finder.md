# Def Finder

* [Home](.)

#### Related:

--------------------------------------------

## Standard Search
The standard search uses search words to find the best matching def.

### Usage

The `|` character can be used to separate search terms.    
Starting a search term with `-` will make it a blacklisted term.

------------------------------------------------

#### Example

**Input:** 
> Beer  

**Best Match:**   
> Beer   
> beer   
> D:\SteamLibrary\steamapps\common\RimWorld\Data\Core\Defs\Drugs\Alcohol_Beer.xml

**Second Best Match:**   
> Wort   
> wort   
> Alcohol_Beer.xml

##### Explanation
The search term is an exact match to the defName 'Beer'.   
The file name of 'Wort' contains the search term.   


------------------------------------------------

#### Example

**Input:** 
> bee

**Best Match:**   
> Beer   
> beer   
> D:\SteamLibrary\steamapps\common\RimWorld\Data\Core\Defs\Drugs\Alcohol_Beer.xml

**Second Best Match:**   
> Meat_Cow    
> beef
> ImpliedDefs

##### Explanation
The labels of 'Beer' and 'Meat_Cow' both start with the search term.

------------------------------------------------

#### Example

**Input:** 
> beef

**Best Match:**   
> Meat_Cow   
> beef    
> ImpliedDefs

**Second Best Match:**   
> Meat_Yak   
> yak beef   
> ImpliedDefs

##### Explanation
The label of 'Meat_Cow' matches the search term 'beef' exactly.   
The label of 'Meat_Yak' contains the search term.

------------------------------------------------

#### Example

**Input:** 
> prevent

**Best Match:**   
> Penoxycyline   
> penoxycyline    
> D:\SteamLibrary\steamapps\common\RimWorld\Data\Core\Defs\Drugs\Penoxycyline.xml    

**Second Best Match:**   
> DeathAcidifier   
> death acidifier   
> Hediffs_BodyParts_Bionic.xml   

##### Explanation
'Penoxycyline' and 'DeathAcidifier' have the search term in their descriptions.

------------------------------------------------

## Xpath Search

![Xpath search no variables demo.](https://media.discordapp.net/attachments/215496692047413249/1342145126247436360/image.png?ex=67dcd2cd&is=67db814d&hm=76c07b3866e5a5cf5426f0f9c026844dede02c8951e15d9bae2db6acb0a019dc&=&format=webp&quality=lossless)

![Xpath search and variable input window.](https://media.discordapp.net/attachments/215496692047413249/1342145894681809007/image.png?ex=67dcd385&is=67db8205&hm=687263c306f95f7971cf562fb4c36a28e630594ef4bfbaa38e4404f809e61459&=&format=webp&quality=lossless)


### Usage

The xpath search supports [NQoL xml variables](NQualityOfLife.XML.Vars).

------------------------------------------------

#### Example

**Input:**   
`Defs/*/*/*[text()="Designator_Forbid"]`

**Output:**   
```xml
Designator_Forbid  
```
  
> Orders   
> orders   
> D:\SteamLibrary\steamapps\common\RimWorld\Data\Core\Defs\Misc\Designations\DesignationCategories.xml

------------------------------------------------

#### Example

**Input:**   
`Defs/*[*/*[text()="Designator_Forbid"]]/defName`

**Output:**   
```xml
<defName>Orders</defName>
```

------------------------------------------------

#### Example

**Input:**   
`Defs/*[*/*[text()="Designator_Forbid"]]`

**Output:**   
```xml
<defName>Orders</defName><label>orders</label><order>900</order><specialDesignatorClasses><li>Designator_Cancel</li><li>Designator_Deconstruct</li><li>Designator_Mine</li><li>Designator_PlantsHarvestWood</li><li>Designator_PlantsCut</li><li>Designator_PlantsHarvest</li><li>Designator_Hunt</li><li>Designator_Slaughter</li><li>Designator_Tame</li><li>Designator_Haul</li><li>Designator_Unforbid</li><li>Designator_Forbid</li><li>Designator_Claim</li><li>Designator_SmoothSurface</li><li>Designator_PaintBuilding</li><li>Designator_PaintFloor</li><li>Designator_RemovePaint</li><li>Designator_PlanAdd</li><li>Designator_PlanRemove</li></specialDesignatorClasses>
```

> Orders   
> orders   
> D:\SteamLibrary\steamapps\common\RimWorld\Data\Core\Defs\Misc\Designations\DesignationCategories.xml
 
------------------------------------------------

## File View
The right half of the def finder UI displays the full parent file of the found def.    

![Full def search tab.](https://media.discordapp.net/attachments/215496692047413249/1342144329052852274/image.png?ex=67dcd20f&is=67db808f&hm=f629b362741b34c4a3a8a92943fb1bd94e594002f5dc542c27bddccfccca6403&=&format=webp&quality=lossless&width=2091&height=1176)

### File Search

--------------------------------------------

## Known Overlapping Mods
> Please note that overlapping mods are not necessarily incompatible.
* 🔗[Xml Patch Helper](https://steamcommunity.com/sharedfiles/filedetails/?id=2810681278)

--------------------------------------------