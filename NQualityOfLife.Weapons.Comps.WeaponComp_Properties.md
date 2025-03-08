# WeaponComp_Properties

#### Related:
* [Verb_Shoot](NQualityOfLife.Weapons.Verb_Shoot)

## XML

```xml
<comps Inherit="True">
    <li Class="NQualityOfLife.Weapons.Comps.WeaponComp_Properties" MayRequire="Niilo007.NiilosQoL">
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

## Usage

Requires the use of: `<verbClass>` `NQualityOfLife.Weapons.Verb_Shoot` `</verbClass>` along with the comp!

### Errors

### Examples

#### Used In Example:
* [WeaponComp_Properties](NQualityOfLife.Weapons.Comps.WeaponComp_Properties)
* [Verb_Shoot](NQualityOfLife.Weapons.Verb_Shoot)

```xml
<verbs>
    <li>
        <verbClass>NQualityOfLife.Weapons.Verb_Shoot</verbClass>
        <hasStandardCommand>true</hasStandardCommand>
        <defaultProjectile>Bullet_NMS_Gun_Panzerschreck</defaultProjectile>
        <forcedMissRadius>0</forcedMissRadius>
        <warmupTime>4.5</warmupTime>
        <ai_AvoidFriendlyFireRadius>8</ai_AvoidFriendlyFireRadius>
        <range>35.9</range>
        <burstShotCount>1</burstShotCount>
        <soundCast>RocketswarmLauncher_Fire</soundCast>
        <soundCastTail>GunTail_Heavy</soundCastTail>
        <onlyManualCast>false</onlyManualCast>
        <targetParams>
            <canTargetLocations>true</canTargetLocations>
        </targetParams>
        <muzzleFlashScale>20</muzzleFlashScale>
    </li>
</verbs>
<comps Inherit="True">
    <li Class="NQualityOfLife.Weapons.Comps.WeaponComp_Properties" MayRequire="Niilo007.NiilosQoL">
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
* [Verb_Shoot](NQualityOfLife.Weapons.Verb_Shoot)

```xml
<verbs>
    <li>
        <verbClass>NQualityOfLife.Weapons.Verb_Shoot</verbClass>
        <hasStandardCommand>true</hasStandardCommand>
        <defaultProjectile>Bullet_NMS_Gun_M1_Garand</defaultProjectile>
        <warmupTime>0.85</warmupTime>
        <range>34.9</range>
        <soundCast>GunShot_NMS_Gun_M1_Garand</soundCast>
        <soundCastTail>GunTail_Medium</soundCastTail>
        <muzzleFlashScale>9</muzzleFlashScale>
    </li>
</verbs>
<comps Inherit="True">
    <li Class="NQualityOfLife.Weapons.Comps.WeaponComp_Properties" MayRequire="Niilo007.NiilosQoL">
        <magazineSize>8</magazineSize>
        <reloadStartSound>NMS_Gun_M1_Garand_Ping</reloadStartSound>
        <reloadTicks>180</reloadTicks>
    </li>
</comps>
```