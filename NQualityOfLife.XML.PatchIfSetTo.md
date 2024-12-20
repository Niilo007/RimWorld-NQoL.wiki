## XML

```xml
<Operation Class="NQualityOfLife.XML.PatchIfSetTo">
    <settingKey>string</settingKey>
    <debugAlwaysEnabled>bool</debugAlwaysEnabled> <!-- false -->
    <mode>string</mode>
    <inverse>bool</inverse> <!-- false -->
    <enabled Class="PatchOperation">

    </enabled>
    <disabled Class="PatchOperation">

    </disabled>
    <done Class="PatchOperation">

    </done>
    <error Class="PatchOperation">

    </error>
</Operation>
```

#### Related:
* [PatchIfEnabledAndModsLoaded](NQualityOfLife.XML.PatchIfEnabledAndModsLoaded)
* [PatchIfSetToAndModsLoaded](NQualityOfLife.XML.PatchIfSetToAndModsLoaded)
* [PatchIfEnabled](NQualityOfLife.XML.PatchIfEnabled)
* [PatchIfEnabledAndExists](NQualityOfLife.XML.PatchIfEnabledAndExists)

## Usage
Does not currently support using settings from other mods, but this is a planned feature.

#### Used In Example:
* [PatchIfEnabled](NQualityOfLife.XML.PatchIfEnabled)
* [Verse.PatchOperationSequence](https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations#PatchOperationSequence)
* [Verse.PatchOperationAdd](https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations#PatchOperationAdd)

```xml

```