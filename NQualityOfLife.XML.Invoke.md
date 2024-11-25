## XML

```xml
<Operation Class="NQualityOfLife.XML.Invoke">
	<type>string</type>
	<propertyGet>string</propertyGet>
	<method>string</method>
	<toVar>string</toVar>
</Operation>
```

#### Related:


## Usage

#### Used In Example:
* [Invoke](NQualityOfLife.XML.Invoke)
* [Log](NQualityOfLife.XML.Log)

The below code will print the following message to the log -> '`NQoL - 0.6445323`'

```xml
<Operation Class="NQualityOfLife.XML.Invoke">
	<type>Rand</type>
	<propertyGet>Value</propertyGet>
	<toVar>{Test}</toVar>
</Operation>
<Operation Class="NQualityOfLife.XML.Log">
	<text>{Test}</text>
</Operation>
```