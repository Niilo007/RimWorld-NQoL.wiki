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

```xml
<Operation Class="NQualityOfLife.XML.PatchIfExists">
	<xpath>Defs/ResearchProjectDef[tab="VanillaExpanded"]</xpath>
	<probe>Defs/ResearchTabDef[defName="VanillaExpanded"]</probe>
	<onlyProbeExists Class="PatchOperationRemove">
		<xpath>Defs/ResearchTabDef[defName="VanillaExpanded"]</xpath>
	</onlyProbeExists>
</Operation>
```