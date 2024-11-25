## XML

```xml
<Operation Class="NQualityOfLife.XML.Log">
	<text>string<text>
	<warning>string<warning>
	<error>string<error>
	<debug>bool<debug>
</Operation>
```

#### Related:
* [WarnIfAnyLoaded](NQualityOfLife.XML.WarnIfAnyLoaded)

## Usage

#### Used In Example:
* [AddOrReplaceIfExists](NQualityOfLife.XML.AddOrReplaceIfExists)
* [Log](NQualityOfLife.XML.Log)

```xml
<Operation Class="NQualityOfLife.XML.AddOrReplaceIfExists">
	<xpath>
		Defs/ResearchProjectDef
		[defName[contains(text(),"Net")]]
		[defName[contains(text(),"Fish")]]
		[not(defName="NQoL_Trapping_Research")]
	</xpath>
	<value>
		<researchViewX>2.00</researchViewX>
		<researchViewY>4.80</researchViewY>
	</value>
	<doesNotExist Class="NQualityOfLife.XML.Log">
		<warning>Did not find any fish trap researches to patch!</warning>
		<debug>true</debug>
	</doesNotExist>
</Operation>
```

#### Used In Example:
* [PatchIfExists](NQualityOfLife.XML.PatchIfExists)
* [Verse.PatchOperationRemove](https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations#PatchOperationRemove)
* [Log](NQualityOfLife.XML.Log)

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