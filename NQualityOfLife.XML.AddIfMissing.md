## Usage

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