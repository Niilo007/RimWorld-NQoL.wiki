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