# Replace
* [Home](.)
#### Related:
* [AddOrReplaceIfExists](NQualityOfLife.XML.AddOrReplaceIfExists)
* [AddOrReplace](NQualityOfLife.XML.AddOrReplace)
* [AddIfMissing](NQualityOfLife.XML.AddIfMissing)
* [AddDeep](NQualityOfLife.XML.AddDeep)

--------------------------------------------------------------------

## XML

```xml
<Operation Class="NQualityOfLife.XML.Replace">
    <xpath>string</xpath>
    <success>Always</success> <!-- Optional -->
    <toVar>string</toVar> <!-- Optional -->
    <value>

    </value>
    <done Class="PatchOperation"> <!-- Optional -->

    </done>
    <error Class="PatchOperation"> <!-- Optional -->

    </error>
</Operation>
```

--------------------------------------------------------------------

## Usage

--------------------------------------------------------------------

### Errors  

--------------------------------------------------------------------

### Examples

#### Used In Example:
* [Replace](NQualityOfLife.XML.Replace)
* [PatchIfEnabledAndExists](NQualityOfLife.XML.PatchIfEnabledAndExists)
* [Log](NQualityOfLife.XML.Log)

```xml
<Operation Class="NQualityOfLife.XML.PatchIfEnabledAndExists">
    <settingKey>NiilosQoL_Settings_Disable_Plant_Rest</settingKey>
    <xpath>Defs/ThingDef[thingClass="Plant"]/thingClass</xpath>
    <toVar>{plantThingClass}</toVar>
    <enabledAndExists Class="NQualityOfLife.XML.Replace">
        <xpath>{plantThingClass}</xpath>
        <value>
            <thingClass>NQualityOfLife.Plants.Plant_NoRest</thingClass>
        </value>
    </enabledAndExists>
    <doesNotExist Class="NQualityOfLife.XML.Log">
        <warning>NQoL [W] - Failed to find any thing with class 'Plant' to change to 'Plant_NoRest'! This means that the patch has no affect. This is un-expected behaviour, and should be reported as a bug, with a modlist / log. (NiilosQoL_Settings_Disable_Plant_Rest)</warning>
    </doesNotExist>
</Operation>
```

--------------------------------------------------------------------