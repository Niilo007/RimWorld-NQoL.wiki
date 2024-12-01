## XML

```xml
<Operation Class="NQualityOfLife.XML.SetAttribute">
    <xpath>string</xpath>
    <attribute>string</attribute>
    <value>string</value>
</Operation>
```

#### Related:
* [GetOrAddAttribute](NQualityOfLife.XML.GetOrAddAttribute)

## Usage

Sets the `<attribute>` of `<xpath>` to `<value>`.

#### Used In Example:
* [SetAttribute](NQualityOfLife.XML.SetAttribute)
* [GetOrAddAttribute](NQualityOfLife.XML.GetOrAddAttribute)

```xml
<Operation Class="NQualityOfLife.XML.GetOrAddAttribute">
    <xpath>Defs/ThingDef[defName="SimpleResearchBench"]</xpath>
    <attribute>Name</attribute>
    <value>SimpleResearchBench</value>
    <toVar>{newOrExistingAttribute}</toVar>
    <done Class="NQualityOfLife.XML.SetAttribute">
        <xpath>Defs/ThingDef[defName="NQoL_ResearchSpot"]</xpath>
        <attribute>ParentName</attribute>
        <value>{newOrExistingAttribute}</value>
    </done>
</Operation>
```