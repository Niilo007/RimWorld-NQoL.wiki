# PatchIfEnabledAndModsLoaded


#### Related:
* [PatchIfModsLoaded](NQualityOfLife.XML.PatchIfModsLoaded)
* [PatchIfSetToAndModsLoaded](NQualityOfLife.XML.PatchIfSetToAndModsLoaded)
* [PatchIfSetTo](NQualityOfLife.XML.PatchIfSetTo)
* [PatchIfEnabled](NQualityOfLife.XML.PatchIfEnabled)
* [PatchIfEnabledAndExists](NQualityOfLife.XML.PatchIfEnabledAndExists)

## XML

```xml
<Operation Class="NQualityOfLife.XML.PatchIfEnabledAndModsLoaded">
    <settingKey>string</settingKey>
    <useName>bool</useName>
    <useId>bool</useId>
    <mode>Any | All | Or | And</mode>
    <debugAlwaysEnabled>bool</debugAlwaysEnabled> <!-- false -->
    <mods>
        <li>string</li>
    </mods>
    <loaded Class="PatchOperation">

    </loaded>
    <notLoaded Class="PatchOperation">

    </notLoaded>
    <disabled Class="PatchOperation">

    </disabled>
    <done Class="PatchOperation"> <!-- Optional -->

    </done>
    <error Class="PatchOperation"> <!-- Optional -->

    </error>
</Operation>
```

## Usage
Does not currently support using settings from other mods, but this is a planned feature.

### Errors  

### Examples

#### Used In Example:
* [PatchIfEnabledAndModsLoaded](NQualityOfLife.XML.PatchIfEnabledAndModsLoaded)
* [Verse.PatchOperationAdd](https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations#PatchOperationAdd)

```xml
<Operation Class="NQualityOfLife.XML.PatchIfEnabledAndModsLoaded">
    <settingKey>NiilosQoL_Settings_Work_CPR</settingKey>
    <mode>Any</mode>
    <useName>true</useName>
    <useId>false</useId>
    <mods>
        <li>Death Rattle [1.4]</li>
        <li>Death Rattle [1.5]</li>
        <li>Death Rattle</li>
        <li>Death Rattle (Continued)</li>
        <li>Death Rattle (Continued) [1.2+]</li>
        <li>Death Rattle Continued [1.2+]</li>
    </mods>
    <loaded Class="PatchOperationAdd">
        <xpath>Defs</xpath>
        <value>
            <JobDef>
                <defName>PerformCPR</defName>
                <driverClass>NQualityOfLife.Medical.JobDriver_Perform_CPR</driverClass>
                <reportString>performing CPR on TargetA.</reportString>
                <casualInterruptible>false</casualInterruptible>
            </JobDef>
            <WorkGiverDef>
                <defName>DoctorPerformCPR</defName>
                <label>perform cpr</label>
                <giverClass>NQualityOfLife.Medical.NQoL_WorkGiver_CPR_Other</giverClass>
                <workType>Doctor</workType>
                <verb>perform CPR on</verb>
                <gerund>performing CPR on</gerund>
                <priorityInType>145</priorityInType>
                <requiredCapacities>
                    <li>Manipulation</li>
                </requiredCapacities>
                <prioritizeSustains>true</prioritizeSustains>
                <emergency>true</emergency>
            </WorkGiverDef>
        </value>
    </loaded>
</Operation>
```