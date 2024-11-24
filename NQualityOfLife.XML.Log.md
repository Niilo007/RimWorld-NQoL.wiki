## XML

```xml
<Operation Class="NQualityOfLife.XML.Log">
	<text>string<text>
	<warning>string<warning>
	<error>string<error>
	<debug>bool<debug>
</Operation>
```

## Usage

```xml
<Operation Class="NQualityOfLife.XML.PatchIfExists">
	<xpath>Defs/ResearchProjectDef[label[contains(text(),"gunsmithing")] or defName="Gunsmithing"]/prerequisites/li[text()="Machining"]</xpath>
	<exists Class="PatchOperationRemove">
		<xpath>Defs/ResearchProjectDef[label[contains(text(),"gunsmithing")] or defName="Gunsmithing"]/prerequisites/li[text()="Machining"]</xpath>
	</exists>
	<doesNotExist Class="NQualityOfLife.XML.Log">
		<warning>Tried to remove 'Machining' from the 'prerequisites' of 'Gunsmithing' but it was not there! A conflicting research overhaul mod may be active.</warning>
	</doesNotExist>
</Operation>
```