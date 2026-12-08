```mermaid
classDiagram
namespace NQoLUnits{
class Farad
}
IMetricSystemFloats ..> Farad : Dependency
namespace NQoLBasicUnits{
        class IMetricSystemFloats
}
IMetricSystem ..> Farad : Dependency
namespace NQoLBasicUnits{
        class IMetricSystem
}
IDimension ..> Farad : Dependency
namespace NQoLBasicUnits{
        class IDimension
}
IInterface ..> Farad : Dependency
namespace Core{
        class IInterface
}
IFloat ..> Farad : Dependency
namespace Core{
        class IFloat
}
IValue1 ..> Farad : Dependency
namespace Core{
        class IValue1
}
IExtendedEquality1 ..> Farad : Dependency
namespace Core{
        class IExtendedEquality1
}
ICastable1 ..> Farad : Dependency
namespace Core{
        class ICastable1
}
AbstractUnit ..> Farad : Dependency
namespace Core{
        class AbstractUnit
}
INewWithValue2 ..> Farad : Dependency
namespace Core{
        class INewWithValue2
}
ISolveFor2 ..> Farad : Dependency
namespace Core{
        class ISolveFor2
}
Permittivity_e -- Farad : Link
namespace NQoLUnits{
        class Permittivity_e
}
Meter ..> Farad : Dependency
namespace NQoLBasicUnits{
        class Meter
}
Second -- Farad : Link
namespace NQoLBasicUnits{
        class Second
}
OhmO -- Farad : Link
namespace NQoLUnits{
        class OhmO
}
Charge -- Farad : Link
namespace NQoLUnits{
        class Charge
}
Volt ..> Farad : Dependency
namespace NQoLUnits{
        class Volt
}
Joule ..> Farad : Dependency
namespace NQoLUnits{
        class Joule
}
Volt2 -- Farad : Link
namespace NQoLUnits{
        class Volt2
}
Dimension ..> Farad : Dependency
namespace NQoLBasicUnits{
        class Dimension
}
```