# PatchIfEnabled

## Usage

The `PatchIfEnabled` attribute can be used to conditionally apply the harmony patch that it is on.  


```csharp
[PatchIfEnabled(false, "NiilosQoL_Settings_Ancient_Radiation")]
[HarmonyPatch(typeof(Rimatomics.DubUtils), nameof(Rimatomics.DubUtils.applyRads), MethodType.Normal)]
internal class NQoL_FixRimAtomicsLogSpam : HarmonyPatch
{

}
```