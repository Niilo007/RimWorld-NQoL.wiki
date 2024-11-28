## XML
```xml
<Operation Class="NQualityOfLife.XML.AddDeep">
    <xpath>string</xpath>
    <probeNode>string</probeNode>
    <value>

    </value>
    <deepValue>

    </deepValue>
    <done Class="PatchOperaion">

    </done>
    <error Class="PatchOperaion">

    </error>
</Operation>
```

#### Related:
* [AddIfMissing](NQualityOfLife.XML.AddIfMissing)

## Usage

`AddDeep` is essentially a more streamlined version of this `AddIfMissing` implementation:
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
Converting the above to:
```xml
<Operation Class="NQualityOfLife.XML.AddDeep">
    <xpath>Defs/ResearchProjectDef[defName="Hydroponics"]</xpath>
    <probeNode>hiddenPrerequisites</probeNode>
    <value>
        <hiddenPrerequisites/>
    </value>
    <deepValue>
        <li>NQoL_Agriculture_Late</li>
        <li>NMS_TillingN</li>
    </deepValue>
</Operation>
```

#### Used In Example:
* [PatchIfExists](NQualityOfLife.XML.PatchIfExists)
* [AddDeep](NQualityOfLife.XML.AddDeep)

```xml
<Operation Class="NQualityOfLife.XML.PatchIfExists">
    <xpath>
        Defs/ResearchProjectDef
        [label[contains(text(),"trap") or contains(text(),"IEDs")]]
        [description[contains(text(),"trap")]]
        [not(defName="NQoL_Trapping_Research")]
        [not(prerequisites/li="NQoL_Trapping_Research")]
    </xpath>
    <exists Class="NQualityOfLife.XML.AddDeep">
        <xpath>
            Defs/ResearchProjectDef
            [label[contains(text(),"trap") or contains(text(),"IEDs")]]
            [description[contains(text(),"trap")]]
            [not(defName="NQoL_Trapping_Research")]
            [not(prerequisites/li="NQoL_Trapping_Research")]
        </xpath>
        <probeNode>hiddenPrerequisites</probeNode>
        <value>
            <hiddenPrerequisites/>
        </value>
        <deepValue>
            <li>NQoL_Trapping_Research</li>
        </deepValue>
    </exists>
</Operation>
```