# Remove
* [Home](.)
#### Related:
* [AddOrReplaceIfExists](NQualityOfLife.XML.AddOrReplaceIfExists)
* [AddOrReplace](NQualityOfLife.XML.AddOrReplace)
* [AddIfMissing](NQualityOfLife.XML.AddIfMissing)
* [AddDeep](NQualityOfLife.XML.AddDeep)
* [Add](NQualityOfLife.XML.Add)
* [Replace](NQualityOfLife.XML.Replace)

----------------------

## XML

```xml
<Operation Class="NQualityOfLife.XML.Remove">
    <xpath>string</xpath>
    <applyVariables>bool</applyVariables> <!-- true -->
    <toVar>string</toVar> <!-- Optional -->
    <count>string</count> <!-- Optional -->
    <done Class="PatchOperation"> <!-- Optional -->

    </done>
    <error Class="PatchOperation"> <!-- Optional -->

    </error>
</Operation>
```

----------------------

## Usage

Used the same way as `Verse.PatchOperationRemove` but supports NQoL xml variables.

----------------------

### `<xpath>`

Used to select the matching nodes that you wish to remove.   
Supports [variables](NQualityOfLife.XML.Vars).

----------------------

### `<applyVariables>`
Apply [variables](NQualityOfLife.XML.Vars) to the `xpath`?

----------------------

### `<toVar>`
The `xpath` gets stored in this [variable](NQualityOfLife.XML.Vars) if provided.

----------------------

### `<count>`
The `count` of removed nodes gets stored in this [variable](NQualityOfLife.XML.Vars) if provided.

----------------------

### `<done>`
The patch operation to perform when this one has completed successfully.

----------------------

### `<error>`
The patch operation to perform if this one fails or errors.

----------------------

### Errors

----------------------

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

----------------------