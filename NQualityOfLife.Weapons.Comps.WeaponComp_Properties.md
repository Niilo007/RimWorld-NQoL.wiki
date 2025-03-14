# WeaponComp_Properties
* [Home](.)
#### Related:
* [Verb_Shoot](NQualityOfLife.Weapons.Verb_Shoot)

## XML

```xml
<comps Inherit="True">
    <li Class="NQualityOfLife.Weapons.Comps.WeaponComp_Properties" MayRequire="Niilo007.NiilosQoL">
        <magazineSize>ushort</magazineSize>
        <reloadTicks>ushort</reloadTicks>
        <reloadSound>SoundDef</reloadSound> <!-- null -->
        <reloadStartSound>SoundDef</reloadStartSound> <!-- Interact_AssaultRifle -->
        <reloadDoneSound>SoundDef</reloadDoneSound> <!-- Interact_Rifle -->
        <postShotSmokeSize>float</postShotSmokeSize> <!-- -1 -->
        <backBlast>bool</backBlast> <!-- false -->
        <durabilityPerShot>byte</durabilityPerShot> <!-- 0 -->
        <debug>bool</debug> <!-- false -->
    </li>
</comps>
```

## Usage

Requires the use of: `<verbClass>` `NQualityOfLife.Weapons.Verb_Shoot` `</verbClass>` along with the comp!    

Using `<verbClass>Verb_Shoot</verbClass>` will work too.    
The class will be changed over to `<verbClass>NQualityOfLife.Weapons.Verb_Shoot</verbClass>` during startup if the comp is present.

If you add the comp to your own def with the `MayRequire="Niilo007.NiilosQoL"` as shown here, NQoL can be a soft dependency.   
No patching or load folders needed!

If you want to use NQoL for the weapon comp as a soft dependency, you must set `verbClass` to: `<verbClass>Verb_Shoot</verbClass>`.    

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

* [WeaponComp_Properties](NQualityOfLife.Weapons.Comps.WeaponComp_Properties)

```xml
<ThingDef ParentName="Base_NMS_SMG">
    <defName>NMS_Gun_MP40_</defName>
    <verbs>
        <li>
            <verbClass>Verb_Shoot</verbClass>
            <hasStandardCommand>true</hasStandardCommand>
            <defaultProjectile>Bullet_NMS_MP40_</defaultProjectile>
            <warmupTime>1</warmupTime>
            <ticksBetweenBurstShots>7</ticksBetweenBurstShots> 
            <burstShotCount>3</burstShotCount>
            <range>20.9</range>
            <soundCast>GunShot_NMS_MP40_</soundCast>
            <soundCastTail>GunTail_Medium</soundCastTail>
            <muzzleFlashScale>9</muzzleFlashScale>
        </li>
    </verbs>
    <comps Inherit="True">
        <li Class="NQualityOfLife.Weapons.Comps.WeaponComp_Properties" MayRequire="Niilo007.NiilosQoL">
            <magazineSize>32</magazineSize>
            <reloadTicks>120</reloadTicks>
            <reloadStartSound>NMS_Gun_MP40_Reload_Start</reloadStartSound>
            <reloadDoneSound>NMS_Gun_MP40_Reload_Done</reloadDoneSound>
            <debug>False</debug>
        </li>
    </comps>
</ThingDef>
```