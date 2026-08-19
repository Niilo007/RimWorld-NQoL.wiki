# Coding Standards And Practices

* [Home](.)

#### Related:

* [Color Definitions](Color-Definitions)

--------------------------------------------

```csharp
#define CONTRACTS_FULL
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
#if !NoUnity
using UnityEngine;
#endif
using NQualityOfLife;
using NQualityOfLife.MiscFixes;
using Math = NQualityOfLife.Utils.Math;
using NQualityOfLife.Settings;
using NQualityOfLife.Utils;
#nullable enable

namespace NQualityOfLife
{
}
```

--------------------------------------------

## Class Structuring

```csharp
public class SomeClass
{
    #region Static Fields And Constants
    private const float __someConstant = 5;
    #endregion
    #region Static Constructor
    static SomeClass()
    {

    }
    #endregion
    #region Nested Types
    #endregion
    #region Fields
    public bool publicField:
    protected float _protectedField;
    private float __privateField;
    #endregion
    #region Constructors
    public SomeClass()
    {

    }
    #endregion
    #region Indexers
    #endregion
    #region Properties
    #endregion
    #region Methods
    #endregion
}
```

--------------------------------------------

## QA Tests

```csharp
[DevTool("QA", true)]
private static bool ToListTests()
{
    int t = 0, s = 0, f = 0;
    Stopwatch stopwatch = Stopwatch.StartNew();
    //...
    stopwatch.Stop();
    return QA.Utils_.PrintTestResults("ToListTests", t, s, f, stopwatch);
}
```

--------------------------------------------

## Harmony

### Patches
* If the patch is applied with a `ApplyPatchesIfEnabled` method then the patch class must inherit from `HarmonyLib.HarmonyPatch` due to the way `ApplyPatchesIfEnabled` is implemented.
* All the input parameters that can be null should be marked [nullable](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/nullable-reference-types).
* Non static patch classes should be [sealed](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/sealed).
```csharp
[PatchIfEnabled(alwaysEnabled: true, message: "debug always enabled")]
[HarmonyPatch(typeof(Verse.ThingDef), nameof(Verse.ThingDef.HasComp), typeof(Type))]
internal sealed class GetCompValidator_Patch : HarmonyPatch
{
    [HarmonyPrefix]
    internal static void Prefix(Type? compType, Verse.ThingDef? __instance)
    {
    }
}
```
* Patch classes can be static if they are applied conditionally with the [PatchIfEnabled](NQualityOfLife.PatchIfEnabled) attribute
```csharp
[PatchIfEnabled(alwaysEnabled: true, message: "debug always enabled")]
[HarmonyPatch(typeof(Verse.ThingDef), nameof(Verse.ThingDef.HasComp), typeof(Type))]
internal static class GetCompValidator_Patch
{
    [HarmonyPrefix]
    internal static void Prefix(Type? compType, Verse.ThingDef? __instance)
    {
    }
}
```

--------------------------------------------

## Definitions

Here will be important definitions for general coding and for NQoL

--------------------------------------------

### Instance

--------------------------------------------

### Shallow Copy

A shallow copy creates a new object with the same values as the original, but it does not create copies of the objects referenced by the original. Instead, both the original and the copy share references to the same instances of any reference-type fields. This means changes to shared referenced objects will affect both the original and the copy.

### Deep Copy

A deep copy is a type of copy where all objects and their references within a class are duplicated, creating an entirely new instance with its own distinct copies of the referenced objects. This ensures that changes made to the copy do not affect the original, and vice versa, as they are completely independent instances.

--------------------------------------------

### Pure

A pure method is a function whose output depends only on its input parameters and has no observable side effects. It does not read from or modify any external state, global variables, I/O systems, or mutable data structures. This makes it predictable, testable, and safe to call multiple times with the same arguments without changing behavior or causing unintended consequences.

#### Example:
```csharp
int Add(int a, int b) => a + b;
```

### Impure

An impure method performs operations that go beyond returning a result based solely on its inputs. It may modify external state, perform I/O (e.g., logging, file access), use randomness, depend on time, or mutate input parameters. Impure functions are often necessary in real-world applications, but they are less predictable and harder to test.

#### Example:
```csharp
int GetRandomValue() => new Random().Next();
```

--------------------------------------------

### Eager
An urgent/eager operation is executed immediately, regardless of whether its result is needed right away. It eagerly computes values or triggers side effects as soon as it is called. This is typical for methods that interact with game state, perform logging, I/O, or update systems in real time.

#### Example:
Calling `.ToList()` on an `IEnumerable<T>` forces immediate [evaluation](#Evaluation).

### Lazy
A lazy operation is deferred—it does not execute until its result is actually needed. This allows for performance optimizations by avoiding unnecessary work, especially in scenarios involving expensive computations, chained transformations, or conditional logic. Lazy [evaluation](#Evaluation) is commonly used in things like IEnumerable<T>, Lazy<T>, and deferred LINQ queries.

#### Example:
`IEnumerable<T>` sequences are not evaluated until [iterated](#Iteration).

--------------------------------------------

### Evaluation

Evaluation is the process of executing an expression or function to produce a result. In programming, this means resolving the value of variables, computing expressions, or performing operations that yield output. Evaluation can be [eager (immediate)](#Eager) or [lazy (deferred)](#Lazy), and may or may not involve side effects depending on whether the logic is [pure](#Pure) or [impure](#Impure).

#### Example:
2 + 2 evaluates to 4; calling a function evaluates its body.

--------------------------------------------

### Iteration

Iteration refers to the process of repeatedly executing a block of code—typically over elements in a collection (like a list or array). Each repetition is called an iteration, and the term iterated describes something that has been processed during one of those repetitions.

In programming, iteration is most commonly done using constructs like for, foreach, while, or with LINQ in C#.

#### Example:
In foreach (var item in list), each item is one iterated element during an iteration over list.

--------------------------------------------

### Mutation 

Mutation refers to the act of changing the state or contents of an existing object or data structure after it has been created. This can involve modifying values in a collection, updating the fields of an object, or changing the contents of a variable that holds a reference to mutable data.

In contrast to immutable operations (which produce new values), mutation has side effects, meaning it changes something that exists outside the local scope of the function or method.

#### Example:
list.Add(5); is a mutation because it modifies the original list by adding an element.  
x = x + 1; is not a mutation if x is a primitive type, but it is a mutation if x is a field in an object being changed.

--------------------------------------------

### Recursion
Recursion is a programming technique in which a function calls itself in order to solve a problem by breaking it down into smaller or simpler subproblems of the same type.

A [recursive](#Recursive) function typically includes:
* A base case, which ends the recursion.
* A recursive case, where the function calls itself with modified arguments.

#### Example:
Calculating factorial:
factorial(n) = n * factorial(n - 1) with the base case factorial(0) = 1.

--------------------------------------------

### Recursive
Recursive describes a function, process, or definition that involves or uses [recursion](#Recursion).
It refers to the self-referential nature of the structure or behavior.

#### Example:
A directory search algorithm that looks inside subdirectories is recursive.

--------------------------------------------

### Scalar
A non-vector number.   
[wikipedia](https://en.wikipedia.org/wiki/Scalar_(mathematics))

--------------------------------------------

### Big-Endian

The first byte in the data is the most significant one.

[wikipedia](https://en.wikipedia.org/wiki/Endianness)

#### Example:
The first `byte` in the array is the most significant bit for the `int`
```csharp
public static int ReadBigEndianInt32(byte[] bytes) => (bytes[0] << 24) + (bytes[1] << 16) + (bytes[2] << 8) + bytes[3];
```
```csharp
public static void WriteBigEndianInt32(Stream stream, int value)
{
    stream.WriteByte((byte)(value >> 24));
    stream.WriteByte((byte)(value >> 16));
    stream.WriteByte((byte)(value >> 8));
    stream.WriteByte((byte)value);
}
```

--------------------------------------------

### Decorated Member

A decorated member refers to a type with an attribute.

#### Examples

The `ClearData` method below has been 'decorated' with a `ImpureAttribute`.  
Meaning that the `ClearData` method is the decorated member.

```csharp
/// <summary></summary>
/// <remarks><see cref="ImpureAttribute.Impurity"/> -&gt; <see cref="ImpureAttribute.Impurity.WritesGlobalState">WritesGlobalState</see></remarks>
[Impure(ImpureAttribute.Impurity.WritesGlobalState)]
internal static void ClearData()
{
    hasData = false;
    _geysers = null;
}
```

------------------------------------------------------------------------------------------------------------------------------------

## Implicitly Pure Methods

```csharp
// Static method with inputs
public static int StaticVoid(int someInt)
{
}
```

## Implicitly Impure Methods

```csharp
// Static void method with inputs
public static void StaticVoid(int someInt)
{
}
```
```csharp
// Static void method with no inputs
public static void StaticVoid()
{
}
```
```csharp
// Static method with no inputs
public static int StaticVoid()
{
}
```

------------------------------------------------------------------------------------------------------------------------------------
