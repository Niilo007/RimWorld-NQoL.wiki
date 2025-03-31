# WarnIfAnyLoaded
* [Home](.)

#### Related:
* [Log](NQualityOfLife.XML.Log)
* [PatchIfModsLoaded](NQualityOfLife.XML.PatchIfModsLoaded)

--------------------------------------------

## XML

```xml
<Operation Class="NQualityOfLife.XML.WarnIfAnyLoaded">
    <text>string<text>
    <warning>string<warning>
    <error>string<error>
    <useName>bool<useName>
    <useId>bool<useId>
    <debug>bool<debug> <!-- false -->
    <mods>
        <li>string</li>
    </mods>
</Operation>
```

--------------------------------------------

## Usage

--------------------------------------------

### Errors  

--------------------------------------------

### Examples

#### Used In Example:
* [WarnIfAnyLoaded](NQualityOfLife.XML.WarnIfAnyLoaded)
* [PatchIfEnabledAndExists](NQualityOfLife.XML.PatchIfEnabledAndExists)
* [Verse.PatchOperationSequence](https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations#PatchOperationSequence)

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

--------------------------------------------