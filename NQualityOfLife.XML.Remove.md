# Remove

#### Related:
* [AddOrReplaceIfExists](NQualityOfLife.XML.AddOrReplaceIfExists)
* [AddOrReplace](NQualityOfLife.XML.AddOrReplace)
* [AddIfMissing](NQualityOfLife.XML.AddIfMissing)
* [AddDeep](NQualityOfLife.XML.AddDeep)

## XML

```xml
<Operation Class="NQualityOfLife.XML.Remove">
    <xpath>string</xpath>
    <success>Always</success> <!-- Optional -->
    <toVar>string</toVar> <!-- Optional -->
    <done Class="PatchOperation"> <!-- Optional -->

    </done>
    <error Class="PatchOperation"> <!-- Optional -->

    </error>
</Operation>
```

## Usage

Used the same way as `Verse.PatchOperationRemove` but supports NQoL xml variables.

### Errors

### Examples

#### Used In Example:
* [Remove](NQualityOfLife.XML.Remove)
* [PatchIfEnabledAndExists](NQualityOfLife.XML.PatchIfEnabledAndExists)
* [Log](NQualityOfLife.XML.Log)

```xml
<Operation Class="NQualityOfLife.XML.PatchIfEnabledAndExists">
    <settingKey>NiilosQoL_Settings_Disable_SunLampTimer</settingKey>
    <xpath>Defs/ThingDef[thingClass="Building_SunLamp" or defName[contains(text(), "SunLamp")]]/comps/li[@Class="CompProperties_Schedule"]</xpath>
    <toVar>{targetXpathSunLampTimer}</toVar>
    <enabledAndExists Class="NQualityOfLife.XML.Remove">
        <xpath>{targetXpathSunLampTimer}</xpath>
    </enabledAndExists>
    <doesNotExist Class="NQualityOfLife.XML.Log">
        <warning>NQoL [W] - (No Action Needed) - Failed to remove sun lamp off period! It was not found or was already removed by some other mod. (NiilosQoL_Settings_Disable_SunLampTimer)</warning>
    </doesNotExist>
</Operation>
```