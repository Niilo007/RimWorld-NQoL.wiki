# RecursiveAttribute
* [Home](.)
#### Related:
* [HasQATesterAttribute](NQualityOfLife.Attributes.HasQATesterAttribute)
* [PatchIfEnabledAttribute](NQualityOfLife.Attributes.PatchIfEnabledAttribute)
* [Recursion](Coding-Standards-And-Practices#recursion)
--------------------------------------------
## C#
```csharp

```
--------------------------------------------
## Usage

The `Recursive` attribute must be used on methods that are self [recursive](Coding-Standards-And-Practices#recursion), or indirectly self [recursive](Coding-Standards-And-Practices#recursion).

--------------------------------------------
### Errors
> NQoL [E] - QA - Un-Declared self recursion in method: 'System.ValueTuple`3[System.Single,System.Single,System.Single] op_Implicit(NQualityOfLife.FloatTriple)'! 

> NQoL [E] - QA - Un-Declared self recursion in method: 'Void SmartPriorityLevelSetter(Verse.Pawn, Verse.WorkTypeDef, RimWorld.SkillDef, Boolean)'! 
--------------------------------------------
### Examples

#### Used In Example:

```csharp

```
--------------------------------------------