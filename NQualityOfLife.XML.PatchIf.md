# PatchIf

#### Related:
* [PatchIfEnabledAndModsLoaded](NQualityOfLife.XML.PatchIfEnabledAndModsLoaded)
* [PatchIfSetToAndModsLoaded](NQualityOfLife.XML.PatchIfSetToAndModsLoaded)
* [PatchIfSetTo](NQualityOfLife.XML.PatchIfSetTo)
* [PatchIfEnabledAndExists](NQualityOfLife.XML.PatchIfEnabledAndExists)
* [PatchIfEnabled](NQualityOfLife.XML.PatchIfEnabled)

## XML

```xml
<Operation Class="NQualityOfLife.XML.PatchIf">
    <expression>string</expression>
    <applyVariables>bool</applyVariables> <!-- true -->
    <toVar>string</toVar> <!-- Optional -->
    <True Class="PatchOperation">

    </True>
    <False Class="PatchOperation">

    </False>
    <done Class="PatchOperation"> <!-- Optional -->

    </done>
    <error Class="PatchOperation"> <!-- Optional -->

    </error>
</Operation>
```

## Usage

The evaluation result gets stored in `toVar` as 'True', 'False' or 'null'

### Errors

### Examples

#### Used In Example:
* [PatchIf](NQualityOfLife.XML.PatchIf)

```xml

```