## XML

```xml
<Operation Class="NQualityOfLife.XML.Add">
    <success>Always</success>
    <xpath>string</xpath>
    <toVar>string</toVar>
    <value>

    </value>
    <done Class="PatchOperation">

    </done>
    <error Class="PatchOperation">

    </error>
</Operation>
```

#### Related:
* [AddOrReplaceIfExists](NQualityOfLife.XML.AddOrReplaceIfExists)
* [AddOrReplace](NQualityOfLife.XML.AddOrReplace)
* [AddIfMissing](NQualityOfLife.XML.AddIfMissing)
* [AddDeep](NQualityOfLife.XML.AddDeep)

## Usage

Used the same way as `Verse.PatchOperationAdd` but supports NQoL xml variables.

* If `<toVar>` is provided, the given `<xpath>` is saved to it.
  * Variable names must begin and end with '`{`' & '`}`'

#### Used In Example:
* [Add](NQualityOfLife.XML.Add)

```xml

```