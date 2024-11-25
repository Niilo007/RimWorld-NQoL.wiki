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