## XML

```xml
<Operation Class="NQualityOfLife.XML.AddOrReplace">
    <success>Always</success>
    <xpath>string</xpath>
    <toVar>string</toVar>
    <value>

    </value>
</Operation>
```

#### Related:
* [AddOrReplaceIfExists](NQualityOfLife.XML.AddOrReplaceIfExists)
* [Add](NQualityOfLife.XML.Add)
* [AddIfMissing](NQualityOfLife.XML.AddIfMissing)
* [AddDeep](NQualityOfLife.XML.AddDeep)

## Usage

* If `<toVar>` is provided, the given `<xpath>` is saved to it.
  * Variable names must begin and end with '`{`' & '`}`'

#### Used In Example:
* [AddOrReplace](NQualityOfLife.XML.AddOrReplace)

```xml
<Operation Class="NQualityOfLife.XML.AddOrReplace">
    <success>Always</success>
    <xpath>Defs/ResearchProjectDef[defName="MF_BasicFurniture"]</xpath>
    <value>
        <tab>NQoL_Progression</tab>
        <researchViewX>2.00</researchViewX>
        <researchViewY>5.60</researchViewY>
    </value>
</Operation>
```