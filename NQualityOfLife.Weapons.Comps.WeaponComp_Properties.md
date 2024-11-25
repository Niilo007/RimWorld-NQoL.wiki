## XML

```xml
<comps Inherit="true">
    <li Class="NQualityOfLife.Weapons.Comps.WeaponComp_Properties">
        <magazineSize>int</magazineSize>
        <reloadTicks>int</reloadTicks>
        <reloadStartSound>SoundDef</reloadStartSound>
        <reloadDoneSound>SoundDef</reloadDoneSound>
        <postShotSmokeSize>float</postShotSmokeSize>
        <backBlast>bool</backBlast>
        <durabilityPerShot>int</durabilityPerShot>
    </li>
</comps>
```

#### Related:

## Usage

Requires the use of: `<verbClass>` `NQualityOfLife.Weapons.Verb_Shoot` `</verbClass>` along with the comp!

#### Used In Example:
* [WeaponComp_Properties](NQualityOfLife.Weapons.Comps.WeaponComp_Properties)

```xml
<comps Inherit="true">
    <li Class="NQualityOfLife.Weapons.Comps.WeaponComp_Properties">
        <magazineSize>1</magazineSize>
        <reloadTicks>300</reloadTicks>
        <reloadStartSound>Machining_Stop</reloadStartSound>
        <reloadDoneSound>Artillery_ShellLoaded</reloadDoneSound>
        <postShotSmokeSize>0.5</postShotSmokeSize>
        <backBlast>true</backBlast>
        <durabilityPerShot>1</durabilityPerShot>
    </li>
</comps>
```

#### Used In Example:
* [WeaponComp_Properties](NQualityOfLife.Weapons.Comps.WeaponComp_Properties)

```xml
<comps Inherit="true">
    <li Class="NQualityOfLife.Weapons.Comps.WeaponComp_Properties">
        <magazineSize>8</magazineSize>
        <reloadStartSound>NMS_Gun_M1_Garand_Ping</reloadStartSound>
        <reloadTicks>180</reloadTicks>
    </li>
</comps>
```