## XML

```xml
<Operation Class="NQualityOfLife.XML.PatchIfEnabledAndModsLoaded">
    <settingKey>string</settingKey>
    <debugAlwaysEnabled>bool</debugAlwaysEnabled>
    <useName>bool</useName>
    <useId>bool</useId>
    <mode>Any | All | Or | And</mode>
    <mods>
        <li>string</li>
    </mods>
    <loaded Class="PatchOperation">

    </loaded>
    <notLoaded Class="PatchOperation">

    </notLoaded>
    <disabled Class="PatchOperation">

    </disabled>
</Operation>
```

#### Related:
* [PatchIfSetToAndModsLoaded](NQualityOfLife.XML.PatchIfSetToAndModsLoaded)
* [PatchIfSetTo](NQualityOfLife.XML.PatchIfSetTo)
* [PatchIfEnabled](NQualityOfLife.XML.PatchIfEnabled)
* [PatchIfEnabledAndExists](NQualityOfLife.XML.PatchIfEnabledAndExists)

## Usage
Does not currently support using settings from other mods, but this is a planned feature.

#### Used In Example:
* [PatchIfEnabledAndModsLoaded](NQualityOfLife.XML.PatchIfEnabledAndModsLoaded)

```xml

```