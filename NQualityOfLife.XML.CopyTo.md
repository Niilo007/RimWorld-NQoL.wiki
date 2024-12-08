## XML

```xml
<Operation Class="NQualityOfLife.XML.CopyTo">
    <xpath>string</xpath>
    <to>string</to>
    <done Class="PatchOperation">

    </done>
    <error Class="PatchOperation">

    </error>
</Operation>
```

#### Related:
* [Add](NQualityOfLife.XML.Add)
* [SetAttribute](NQualityOfLife.XML.SetAttribute)
* [GetOrAddAttribute](NQualityOfLife.XML.GetOrAddAttribute)
* [AddTextVariable](NQualityOfLife.XML.AddTextVariable)
* [ClearVariable](NQualityOfLife.XML.ClearVariable)
* [PrintVariables](NQualityOfLife.XML.PrintVariables)

## Usage

Makes a copy of the node at `xpath` and pastes it to the location specified by `to`.

#### Used In Example:
* [CopyTo](NQualityOfLife.XML.CopyTo)
* [PatchIfEnabledAndExists](NQualityOfLife.XML.PatchIfEnabledAndExists)
* [Verse.PatchOperationSequence](https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations#PatchOperationSequence)
* [Replace](NQualityOfLife.XML.Replace)
* [AddTextVariable](NQualityOfLife.XML.AddTextVariable)
* [Log](NQualityOfLife.XML.Log)
* [ClearVariable](NQualityOfLife.XML.ClearVariable)

```xml
<Operation Class="NQualityOfLife.XML.PatchIfEnabledAndExists">
    <settingKey>tba crash landing</settingKey>
    <xpath>Defs/ScenarioDef[defName="Crashlanded"]</xpath>
    <toVar>{BaseCrashLanding}</toVar>
    <debugAlwaysEnabled>true</debugAlwaysEnabled>
    <enabledAndExists Class="PatchOperationSequence">
        <operations>
            <li Class="NQualityOfLife.XML.CopyTo">
                <xpath>{BaseCrashLanding}</xpath>
                <to>Defs</to>
                <done Class="NQualityOfLife.XML.Replace">
                    <xpath>{BaseCrashLanding}[2]/defName</xpath>
                    <value>
                        <defName>NQoL_Crashlanded</defName>
                    </value>
                    <done Class="NQualityOfLife.XML.AddTextVariable">
                        <value>Defs/ScenarioDef[defName="NQoL_Crashlanded"]</value>
                        <toVar>{CopyOfBaseCrashLanding}</toVar>
                        <done Class="NQualityOfLife.XML.AddTextVariable">
                            <xpath>{CopyOfBaseCrashLanding}</xpath>
                            <toVar>{CopyOfBaseCrashLanding_AsText}</toVar>
                        </done>
                    </done>
                </done>
            </li>
            <li Class="NQualityOfLife.XML.Log">
                <text>Copy: {CopyOfBaseCrashLanding_AsText}</text>
            </li>
            <li Class="NQualityOfLife.XML.ClearVariable">
                <names>
                    <li>{CopyOfBaseCrashLanding}</li>
                    <li>{CopyOfBaseCrashLanding_AsText}</li>
                    <li>{BaseCrashLanding}</li>
                </names>
            </li>
        </operations>
    </enabledAndExists>
    <enabledAndDoesNotExist Class="NQualityOfLife.XML.Log">
        <warning>Failed to find the base 'Crashlanded' ScenarioDef!</warning>
    </enabledAndDoesNotExist>
</Operation>
```