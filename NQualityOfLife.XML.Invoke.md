# Invoke

* [Home](.)

#### Related:
* [Utils.Reflection_](NQualityOfLife.Utils.Reflection_)
* [Utils.Reflection_.Invoker](NQualityOfLife.Utils.Reflection_.Invoker)
* [Utils.Reflection_.Invoker.Invoke_Method](NQualityOfLife.Utils.Reflection_.Invoker.Invoke_Method)
* [Utils.Reflection_.ComparisonHelper](NQualityOfLife.Utils.Reflection_.ComparisonHelper)
* [Vars](NQualityOfLife.XML.Vars)

--------------------------------------------

## XML

```xml
<Operation Class="NQualityOfLife.XML.Invoke">
    <type>string</type>
    <propertyGet>string</propertyGet>
    <method>string</method>
    <toVar>string</toVar> <!-- Optional -->
    <parameters>
        <li>string</li>
    </parameters>
    <done Class="PatchOperation"> <!-- Optional -->

    </done>
    <error Class="PatchOperation"> <!-- Optional -->

    </error>
</Operation>
```

--------------------------------------------

## Usage

Currently allows invoking methods or property getters that do not take any input parameters.   
If the invoked method or property has a return type other than void, and `toVar` is given; the result will be converted to string and stored in `toVar`

If namespace is not specified, will default to `Verse.`

--------------------------------------------

### Parameter Formatting

#### Float
The parameter must end with `f` or `F` or contain `.` to be parsed as a `float`.
```xml
<parameters>
    <li>0.5f</li> 
    <li>0.5F</li> 
    <li>0.5</li>
    <li>500f</li>
    <li>0f</li>
    <li>500.0</li> 
</parameters>
```
--------------------------------------------
#### Int
The parameter must not contain decimals to be parsed as an `int`.
```xml
<parameters>
    <li>5</li>
    <li>500</li> 
</parameters>
```
--------------------------------------------

#### Double
The parameter must end with `d` or `D` to be parsed as a `double`.
```xml
<parameters>
    <li>0.5d</li> 
    <li>0.5D</li> 
    <li>5000D</li> 
    <li>5000d</li> 
</parameters>
```
--------------------------------------------
#### String
The parameter must begin and end with `"` to be parsed as a `string`.
```xml
<parameters>
    <li>"500"</li>
    <li>"ABC"</li> 
    <li>"abc"</li> 
    <li>"0.5d"</li> 
    <li>"True"</li>
    <li>"false"</li>
</parameters>
```
--------------------------------------------
#### Char
The parameter must begin and end with `'` to be parsed as a `char`.
```xml
<parameters>
    <li>'A'</li> 
    <li>'b'</li>
    <li>'c'</li>  
    <li>'5'</li> 
    <li>','</li> 
    <li>'.'</li> 
</parameters>
```
--------------------------------------------
#### Bool
```xml
<parameters>
    <li>true</li>
    <li>True</li>
    <li>false</li>
    <li>False</li>
</parameters>
```

--------------------------------------------

#### Degrees
```xml
<parameters>
    <li>360°</li>
    <li>0°</li>
    <li>25.53°</li>
    <li>-314°</li>
</parameters>
```

--------------------------------------------

### Errors

--------------------------------------------

### Examples

#### Used In Example:
* [Invoke](NQualityOfLife.XML.Invoke)
* Verse.Log.Message

The below code will print the following message to the log -> '`Hello World!`'

```xml
<Operation Class="NQualityOfLife.XML.Invoke">
    <type>Log</type>
    <method>Message</method>
    <parameters>
        <li>"Hello World!"</li>
    </parameters>
</Operation>
```

--------------------------------------------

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

--------------------------------------------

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

--------------------------------------------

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

--------------------------------------------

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

--------------------------------------------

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

--------------------------------------------

#### Used In Example:
* [Invoke](NQualityOfLife.XML.Invoke)
* [Log](NQualityOfLife.XML.Log)
* [ClearVariable](NQualityOfLife.XML.ClearVariable)
* [Common.SubstringInsideOf_Exclusive](NQualityOfLife.Utils.Common.SubstringInsideOf_Exclusive)
* [Common.FirstSymbol](NQualityOfLife.Utils.Common.FirstSymbol)

The below code will print the following messages to the log -> '`NQoL - Testing`' -> '`NQoL - T`'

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
        <done Class="NQualityOfLife.XML.Invoke">
            <type>NQualityOfLife.Utils.Common</type>
            <method>FirstSymbol</method>
            <parameters>
                <li>"{Test}"</li>
            </parameters>
            <toVar>{Test_Char}</toVar>
            <done Class="NQualityOfLife.XML.Log">
                <text>{Test_Char}</text>
                <done Class="NQualityOfLife.XML.ClearVariable">
                    <names>
                        <li>{Test}</li>
                        <li>{Test_Char}</li>
                    </names>
                </done>
            </done>
        </done>
    </done>
</Operation>
```

--------------------------------------------

#### Used In Example:
* [Invoke](NQualityOfLife.XML.Invoke)
* [Log](NQualityOfLife.XML.Log)
* [ClearVariable](NQualityOfLife.XML.ClearVariable)
* [Common.SubstringAfter](NQualityOfLife.Utils.Common.SubstringAfter)
* System.DateTime.Now

The below code will print the following message to the log -> '`NQoL - XML Patches Start: 10:36:42 PM`'

```xml
<Operation Class="NQualityOfLife.XML.Invoke">
    <type>System.DateTime</type>
    <propertyGet>Now</propertyGet>
    <toVar>{now}</toVar>
    <done Class="NQualityOfLife.XML.Invoke"> 
        <type>NQualityOfLife.Utils.Common</type>
        <method>SubstringAfter</method>
        <toVar>{nowSub}</toVar>
        <parameters>
            <li>"{now}"</li>
            <li>' '</li>
        </parameters>
        <done Class="NQualityOfLife.XML.Log"> 
            <text>XML Patches Start: {nowSub}</text>
            <done Class="NQualityOfLife.XML.ClearVariable">
                <name>{nowSub}</name>
            </done>
        </done>
        <error Class="NQualityOfLife.XML.Log"> 
            <warning>Failed to get: 'SubstringAfter'!</warning>
        </error>
    </done>
    <error Class="NQualityOfLife.XML.Log"> 
        <warning>Failed to get: 'System.DateTime:Now'!</warning>
    </error>
</Operation>
<Operation Class="NQualityOfLife.XML.ClearVariable">
    <name>{now}</name>
</Operation>
```

--------------------------------------------

#### Used In Example:
* [Utils.Rand](NQualityOfLife.Utils.Rand)
* [Invoke](NQualityOfLife.XML.Invoke)
* [Log](NQualityOfLife.XML.Log)
* [ClearVariable](NQualityOfLife.XML.ClearVariable)
* [Units.Degrees](NQualityOfLife.Units.Degrees)

The below code will print the following message to the log -> '`NQoL - Results: RandDegrees: '31.73104°' / Value: '31.73104'`'

```xml
<Operation Class="NQualityOfLife.XML.Invoke">
    <type>NQualityOfLife.Utils.Rand</type>
    <method>RandDegrees</method>
    <toVar>{deg}</toVar>
    <done Class="NQualityOfLife.XML.Invoke">
        <type>NQualityOfLife.Units.Degrees</type>
        <propertyGet>Value</propertyGet>
        <parameters>
            <li>{deg}</li>
        </parameters>
        <toVar>{degVal}</toVar>
        <done Class="NQualityOfLife.XML.Log">
            <applyVariables>true</applyVariables>
            <message>Results: RandDegrees: '{deg}' / Value: '{degVal}'</message>
            <done Class="NQualityOfLife.XML.ClearVariable">
                <names>
                    <li>{deg}</li>
                    <li>{degVal}</li>
                </names>
            </done>
            <error Class="NQualityOfLife.XML.Log">
                <warning>Error in invoke test!</warning>
            </error>
        </done>
        <error Class="NQualityOfLife.XML.Log">
            <warning>Error in invoke test!</warning>
        </error>
    </done>
    <error Class="NQualityOfLife.XML.Log">
        <warning>Failed to get: 'NQualityOfLife.Utils.Rand:RandDegrees'!</warning>
    </error>
</Operation>
```

--------------------------------------------