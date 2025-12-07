# Insert
* [Home](.)
#### Related:
* [AddOrReplaceIfExists](NQualityOfLife.XML.AddOrReplaceIfExists)
* [AddOrReplace](NQualityOfLife.XML.AddOrReplace)
* [AddIfMissing](NQualityOfLife.XML.AddIfMissing)
* [AddDeep](NQualityOfLife.XML.AddDeep)
* [Add](NQualityOfLife.XML.Add)
* [Remove](NQualityOfLife.XML.Remove)
* [Replace](NQualityOfLife.XML.Replace)

------------------------------------------------------

## XML

```xml
<Operation Class="NQualityOfLife.XML.Insert">
    <xpath>string</xpath>
    <toVar>string</toVar> <!-- Optional -->
    <count>string</count> <!-- Optional -->
    <order>Prepend</order>
    <value>

    </value>
    <done Class="PatchOperation"> <!-- Optional -->

    </done>
    <error Class="PatchOperation"> <!-- Optional -->

    </error>
</Operation>
```

------------------------------------------------------

## Usage

* If `<toVar>` is provided, the given `<xpath>` is saved to it.
  * Variable names must begin and end with '`{`' & '`}`'

----------------------

### xpath

Used to select the matching nodes that you wish to add the `value` to.
Supports [variables](NQualityOfLife.XML.Vars).

----------------------

### order

Insert the `<value>` before: `Prepend` or after: `Append` the target `xpath` node.

----------------------

### applyVariables
Apply [variables](NQualityOfLife.XML.Vars) to the `<xpath>` and to the text contained in `<value>`?

----------------------

### toVar
The `<xpath>` gets stored in this [variable](NQualityOfLife.XML.Vars) if provided.

----------------------

### count
The `count` of how many insertions were done gets stored in this [variable](NQualityOfLife.XML.Vars) if provided.

----------------------

### done
The patch operation to perform when this one has completed successfully.

----------------------

### error
The patch operation to perform if this one fails or errors.

----------------------

### Errors  

------------------------------------------------------

### Examples

#### Used In Example:
* [Insert](NQualityOfLife.XML.Insert)
* [ClearVariable](NQualityOfLife.XML.ClearVariable)
* [Log](NQualityOfLife.XML.Log)

```xml
<li Class="NQualityOfLife.XML.Insert">
    <applyVariables>true</applyVariables>
    <xpath>{RadioactiveBarrelsAndStuff}[tickerType="Normal"][alwaysFlee="true"]/description/text()</xpath>
    <order>Append</order>
    <value>\n\nIt seems to radiate a lot of heat but there is no visible power source.\n\nThere are colorful abstract symbols painted on it.</value>
    <error Class="NQualityOfLife.XML.Log">
        <errorMessage>Error trying to modify descriptions of ancient radioactive buildings! (NiilosQoL_Settings_Ancient_Radiation)</errorMessage>
    </error>
</li>
<li Class="NQualityOfLife.XML.ClearVariable">
    <name>{RadioactiveBarrelsAndStuff}</name>
</li>
```

------------------------------------------------------