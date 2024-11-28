## XML

```xml
<Operation Class="NQualityOfLife.XML.AddIfMissing">
    <xpath>string</xpath>
    <probeNode>string</probeNode>
    <value>

    </value>
    <done Class="PatchOperation">

    </done>
    <error Class="PatchOperation">

    </error>
</Operation>
```

#### Related:
* [AddDeep](NQualityOfLife.XML.AddDeep)
* [Add](NQualityOfLife.XML.Add)
* [AddOrReplace](NQualityOfLife.XML.AddOrReplace)

## Usage

#### Used In Example:
* [AddIfMissing](NQualityOfLife.XML.AddIfMissing)
* [Verse.PatchOperationAdd](https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations#PatchOperationAdd)

```xml
<Operation Class="NQualityOfLife.XML.AddIfMissing">
    <xpath>Defs/ResearchProjectDef[defName="Hydroponics"]</xpath>
    <probeNode>hiddenPrerequisites</probeNode>
    <value>
        <hiddenPrerequisites/>
    </value>
    <done Class="PatchOperationAdd">
        <xpath>Defs/ResearchProjectDef[defName="Hydroponics"]/hiddenPrerequisites</xpath>
        <value>
            <li>NQoL_Agriculture_Late</li>
            <li>NMS_TillingN</li>
        </value>
    </done>
</Operation>
```