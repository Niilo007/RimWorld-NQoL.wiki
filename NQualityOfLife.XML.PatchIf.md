# PatchIf
* [Home](.)
#### Related:
* [PatchIfEnabledAndModsLoaded](NQualityOfLife.XML.PatchIfEnabledAndModsLoaded)
* [PatchIfSetToAndModsLoaded](NQualityOfLife.XML.PatchIfSetToAndModsLoaded)
* [PatchIfSetTo](NQualityOfLife.XML.PatchIfSetTo)
* [PatchIfEnabledAndExists](NQualityOfLife.XML.PatchIfEnabledAndExists)
* [PatchIfEnabled](NQualityOfLife.XML.PatchIfEnabled)

--------------------------------------------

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

--------------------------------------------

## Usage

Currently supports expressions in the formats:    
* `<expression>true == true</expression>`
* `<expression>{var} == true</expression>`
* `<expression>{var} >= {var}</expression>`
* `<expression>"{var}" == "Some String"</expression>`

The expression variables follow the same convention as [Invoke](NQualityOfLife.XML.Invoke) and [Utils.Reflection_.Invoker](NQualityOfLife.Utils.Reflection_.Invoker).

The evaluation result gets stored in `toVar` as 'True', 'False' or 'null'

--------------------------------------------

### Errors

--------------------------------------------

### Examples

#### Used In Example:
* [PatchIf](NQualityOfLife.XML.PatchIf)

```xml

```

--------------------------------------------