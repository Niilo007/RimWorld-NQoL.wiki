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

Currently allows invoking methods or property getters that do not take any input parameters.   
If the invoked method or property has a return type other than void, and `toVar` is given; the result will be converted to string and stored in `toVar`

#### Used In Example:
* [Invoke](NQualityOfLife.XML.Invoke)
* [Log](NQualityOfLife.XML.Log)
* [ClearVariable](NQualityOfLife.XML.ClearVariable)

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

<Operation Class="NQualityOfLife.XML.ClearVariable">
    <name>{Test}</name>
</Operation>
```