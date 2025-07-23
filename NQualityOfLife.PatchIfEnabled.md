Page moved to: [NQualityOfLife.Attributes.PatchIfEnabledAttribute](NQualityOfLife.Attributes.PatchIfEnabledAttribute)

<!--

# PatchIfEnabled
* [Home](.)
#### Related:
* [HasQATester](NQualityOfLife.HasQATester)
* [Recursive](NQualityOfLife.Recursive)
* [NQualityOfLife.XML.PatchIfModsLoaded](NQualityOfLife.XML.PatchIfModsLoaded)
* [NQualityOfLife.XML.PatchIfSetToAndModsLoaded](NQualityOfLife.XML.PatchIfSetToAndModsLoaded)
* [NQualityOfLife.XML.PatchIfSetTo](NQualityOfLife.XML.PatchIfSetTo)
* [NQualityOfLife.XML.PatchIfEnabled](NQualityOfLife.XML.PatchIfEnabled)
* [NQualityOfLife.XML.PatchIfEnabledAndExists](NQualityOfLife.XML.PatchIfEnabledAndExists)
--------------------------------------------
## C#
```csharp
public PatchIfEnabledAttribute(string settingKey, bool alwaysEnabled = false)
{

}
```
```csharp
public PatchIfEnabledAttribute(string settingKey, string orSettingKey, bool alwaysEnabled = false)
{

}
```
```csharp
public PatchIfEnabledAttribute(string settingKey, string orSettingKey, string setTo, bool alwaysEnabled = false)
{

}
```
```csharp
public PatchIfEnabledAttribute(params string[] anySettingKey)
{

}
```
```csharp
public PatchIfEnabledAttribute(bool alwaysEnabled, string message = "debug always enabled")
{

}
```
--------------------------------------------
## Usage
The `PatchIfEnabled` attribute can be used to conditionally apply the harmony patch that it is on.  

--------------------------------------------

### Errors  

--------------------------------------------
### Examples

#### Used In Example:

```csharp
[PatchIfEnabled("NiilosQoL_Settings_Ancient_Radiation")]
[HarmonyPatch(typeof(Rimatomics.DubUtils), nameof(Rimatomics.DubUtils.applyRads), MethodType.Normal)]
internal sealed class NQoL_FixRimAtomicsLogSpam : HarmonyPatch
{

}
```
--------------------------------------------

-->