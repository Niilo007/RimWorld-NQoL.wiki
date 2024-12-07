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

If namespace is not specified, will default to `Verse.`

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

```xml
<Operation Class="NQualityOfLife.XML.Invoke">
    <type>Rand</type>
    <propertyGet>Value</propertyGet>
    <toVar>{Test}</toVar>
    <done Class="NQualityOfLife.XML.Log">
        <text>{Test}</text>
        <done Class="NQualityOfLife.XML.ClearVariable">
            <name>{Test}</name>
        </done>
    </done>
</Operation>
```

#### Used In Example:
* [Invoke](NQualityOfLife.XML.Invoke)
* [Log](NQualityOfLife.XML.Log)
* [ClearVariable](NQualityOfLife.XML.ClearVariable)

The below code will print the following message to the log -> '`NQoL - 0.420460540899183`'

```xml
<Operation Class="NQualityOfLife.XML.Invoke">
    <type>NQualityOfLife.Utils.Rand</type>
    <propertyGet>Value</propertyGet>
    <toVar>{Test}</toVar>
    <done Class="NQualityOfLife.XML.Log">
        <text>{Test}</text>
        <done Class="NQualityOfLife.XML.ClearVariable">
            <name>{Test}</name>
        </done>
    </done>
</Operation>
```

#### Used In Example:
* [Invoke](NQualityOfLife.XML.Invoke)
* [Log](NQualityOfLife.XML.Log)
* [ClearVariable](NQualityOfLife.XML.ClearVariable)
* [Rand.Chance](NQualityOfLife.Utils.Rand.Chance)

The below code will print one of the following message to the log -> '`NQoL - True`' or '`NQoL - False`'

```xml
<Operation Class="NQualityOfLife.XML.Invoke">
    <type>NQualityOfLife.Utils.Rand</type>
    <method>Chance</method>
    <parameters>
        <li>0.5f</li>
    </parameters>
    <toVar>{Test}</toVar>
    <done Class="NQualityOfLife.XML.Log">
        <text>{Test}</text>
        <done Class="NQualityOfLife.XML.ClearVariable">
            <name>{Test}</name>
        </done>
    </done>
</Operation>
```

#### Used In Example:
* [Invoke](NQualityOfLife.XML.Invoke)
* [Log](NQualityOfLife.XML.Log)
* [ClearVariable](NQualityOfLife.XML.ClearVariable)
* [Common.SubstringInsideOf_Inclusive](NQualityOfLife.Utils.Common.SubstringInsideOf_Inclusive)

The below code will print the following message to the log -> '`NQoL - .Testing.`'

```xml
<Operation Class="NQualityOfLife.XML.Invoke">
    <type>NQualityOfLife.Utils.Common</type>
    <method>SubstringInsideOf_Inclusive</method>
    <parameters>
        <li>"Invoke.Testing.Call"</li>
        <li>'.'</li>
        <li>'.'</li>
    </parameters>
    <toVar>{Test}</toVar>
    <done Class="NQualityOfLife.XML.Log">
        <text>{Test}</text>
        <done Class="NQualityOfLife.XML.ClearVariable">
            <name>{Test}</name>
        </done>
    </done>
</Operation>
```

#### Used In Example:
* [Invoke](NQualityOfLife.XML.Invoke)
* [Log](NQualityOfLife.XML.Log)
* [ClearVariable](NQualityOfLife.XML.ClearVariable)
* [Common.SubstringInsideOf_Exclusive](NQualityOfLife.Utils.Common.SubstringInsideOf_Exclusive)

The below code will print the following message to the log -> '`NQoL - Testing`'

```xml
<Operation Class="NQualityOfLife.XML.Invoke">
    <type>NQualityOfLife.Utils.Common</type>
    <method>SubstringInsideOf_Exclusive</method>
    <parameters>
        <li>"Invoke.Testing.Call"</li>
        <li>'.'</li>
        <li>'.'</li>
    </parameters>
    <toVar>{Test}</toVar>
    <done Class="NQualityOfLife.XML.Log">
        <text>{Test}</text>
        <done Class="NQualityOfLife.XML.ClearVariable">
            <name>{Test}</name>
        </done>
    </done>
</Operation>
```