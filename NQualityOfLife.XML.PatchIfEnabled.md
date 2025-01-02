# PatchIfEnabled


#### Related:
* [PatchIfEnabledAndModsLoaded](NQualityOfLife.XML.PatchIfEnabledAndModsLoaded)
* [PatchIfSetToAndModsLoaded](NQualityOfLife.XML.PatchIfSetToAndModsLoaded)
* [PatchIfSetTo](NQualityOfLife.XML.PatchIfSetTo)
* [PatchIfEnabledAndExists](NQualityOfLife.XML.PatchIfEnabledAndExists)

## XML

```xml
<Operation Class="NQualityOfLife.XML.PatchIfEnabled">
    <settingKey>string</settingKey>
    <applyVariables>bool</applyVariables> <!-- true -->
    <debugAlwaysEnabled>bool</debugAlwaysEnabled> <!-- false -->
    <enabled Class="PatchOperation">

    </enabled>
    <disabled Class="PatchOperation">

    </disabled>
    <done Class="PatchOperation"> <!-- Optional -->

    </done>
    <error Class="PatchOperation"> <!-- Optional -->

    </error>
</Operation>
```

## Usage
Does not currently support using settings from other mods, but this is a planned feature.

### Errors

### Examples

#### Used In Example:
* [PatchIfEnabled](NQualityOfLife.XML.PatchIfEnabled)
* [Verse.PatchOperationSequence](https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations#PatchOperationSequence)
* [Verse.PatchOperationAdd](https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations#PatchOperationAdd)

```xml
<Operation Class="NQualityOfLife.XML.PatchIfEnabled">
    <settingKey>NiilosQoL_Settings_Research_Changes_A</settingKey>
    <enabled Class="PatchOperationSequence">
        <operations>
            <li Class="PatchOperationAdd">
                <xpath>Defs</xpath>
                <value>
                    <ResearchProjectDef ParentName="NQoL_Progression_Project">
                        <defName>NQoL_Trapping_Research</defName>
                        <label>trapping</label>
                        <description>Learn how to make simple traps.</description>
                        <baseCost>50</baseCost>
                        <techLevel>Neolithic</techLevel>
                        <tags>
                            <li>ClassicStart</li>
                            <li>TribalStart</li>
                        </tags>
                        <researchViewX>0.00</researchViewX>
                        <researchViewY>4.80</researchViewY>
                    </ResearchProjectDef>
                </value>
            </li>
        </operations>
    </enabled>
</Operation>
```