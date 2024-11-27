## XML

```xml
<Operation Class="NQualityOfLife.XML.PatchIfEnabledAndExists">
    <settingKey>string</settingKey>
    <debugAlwaysEnabled>false</debugAlwaysEnabled>
    <xpath>string</xpath>
    <toVar>string</toVar>
    <enabledAndExists Class="PatchOperation"/>
    <disabledAndExists Class="PatchOperation"/>
    <enabledAndDoesNotExist Class="PatchOperation"/>
    <disabledAndDoesNotExist Class="PatchOperation"/>
    <doesNotExist Class="PatchOperation"/>
</Operation>
```

#### Related:
* [PatchIfExists](NQualityOfLife.XML.PatchIfExists)
* [PatchIfEnabled](NQualityOfLife.XML.PatchIfEnabled)

## Usage
Does not currently support using settings from other mods, but this is a planned feature.

#### Used In Example:
* [PatchIfEnabledAndExists](NQualityOfLife.XML.PatchIfEnabledAndExists)
* [Verse.PatchOperationSequence](https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations#PatchOperationSequence)
* [WarnIfAnyLoaded](NQualityOfLife.XML.WarnIfAnyLoaded)

```xml
<Operation Class="NQualityOfLife.XML.PatchIfEnabledAndExists">
    <settingKey>NiilosQoL_Settings_Warn_About_Mods</settingKey>
    <xpath>Defs</xpath>
    <enabledAndExists Class="PatchOperationSequence">
        <operations>
            <li Class="NQualityOfLife.XML.WarnIfAnyLoaded">
                <useName>true</useName>
                <useId>true</useId>
                <warning>NQoL Notice - ###Weight price## | Niilo's QoL - Have overlapping functionality! - Sort items by 'value / mass'</warning>
                <mods>
                    <li>deivisis.weightprice</li>
                    <li>Weight price</li>
                    <li>Weight price (Continued)</li>
                </mods>
            </li>
        </operations>
    </enabledAndExists>
</Operation>
```

#### Used In Example:
* [PatchIfEnabledAndExists](NQualityOfLife.XML.PatchIfEnabledAndExists)
* [Remove](NQualityOfLife.XML.Remove)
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