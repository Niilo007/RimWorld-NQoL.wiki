# Coding Standards And Practices

* [Home](.)

#### Related:

--------------------------------------------

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using NQualityOfLife;
using NQualityOfLife.MiscFixes;
using NQualityOfLife.Settings;
using NQualityOfLife.Utils;
using UnityEngine;
#nullable enable

namespace NQualityOfLife
{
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

## Definitions

Here will be important definitions for general coding and for NQoL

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