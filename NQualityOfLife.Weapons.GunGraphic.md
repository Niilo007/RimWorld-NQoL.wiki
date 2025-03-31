# GunGraphic
* [Home](.)
#### Related:
* [Verb_Shoot](NQualityOfLife.Weapons.Verb_Shoot)
* [WeaponComp_Properties](NQualityOfLife.Weapons.Comps.WeaponComp_Properties)
* [WeaponComp](NQualityOfLife.Weapons.Comps.WeaponComp)

------------------------------------------------------

## XML

```xml
<ThingDef>
    <graphicData>
        <graphicClass>NQualityOfLife.Weapons.GunGraphic</graphicClass>
    </graphicData>
</ThingDef>
```

------------------------------------------------------

## Usage

------------------------------------------------------

### Errors

The below error is given if the `bipodGraphic` is given, but the weapon def doesn't have the `NQualityOfLife.Weapons.GunGraphic` `graphicClass`.
> Config error in NMS_Gun_MG34_B: 'NQualityOfLife.Weapons.Comps.WeaponComp_Properties' - 'NMS_Gun_MG34_B' - 'bipodGraphic' requires the weapon to use: 'NQualityOfLife.Weapons.GunGraphic' currently has: 'Verse.Graphic_Single'

------------------------------------------------------

### Examples

#### Used In Example:
* [GunGraphic](NQualityOfLife.Weapons.GunGraphic)

```xml
<ThingDef Name="Base_NMS_Gun" ParentName="BaseHumanMakeableGun" Abstract="true">
    <graphicData>
        <graphicClass>NQualityOfLife.Weapons.GunGraphic</graphicClass>
    </graphicData>
    <soundInteract>Interact_Rifle</soundInteract>
    <weaponClasses>
        <li>Ranged</li>
    </weaponClasses>
    <tradeTags>
        <li>WeaponRanged</li>
    </tradeTags>
    <weaponTags>
        <li>Gun</li>
    </weaponTags>
</ThingDef>
```

------------------------------------------------------