```mermaid
classDiagram
namespace NQoLUnits{
class Pascal
}
Newton -- Pascal : Link
namespace NQoLUnits{
        class Newton
}
Area -- Pascal : Link
namespace Core{
        class Area
}
Joule -- Pascal : Link
namespace NQoLUnits{
        class Joule
}
Volume -- Pascal : Link
namespace NQoLBasicUnits{
        class Volume
}
IMetricSystemFloats ..> Pascal : Dependency
namespace NQoLBasicUnits{
        class IMetricSystemFloats
}
IMetricSystem ..> Pascal : Dependency
namespace NQoLBasicUnits{
        class IMetricSystem
}
IDimension ..> Pascal : Dependency
namespace NQoLBasicUnits{
        class IDimension
}
IInterface ..> Pascal : Dependency
namespace Core{
        class IInterface
}
IFloat ..> Pascal : Dependency
namespace Core{
        class IFloat
}
IValue1 ..> Pascal : Dependency
namespace Core{
        class IValue1
}
IExtendedEquality1 ..> Pascal : Dependency
namespace Core{
        class IExtendedEquality1
}
ISolveFor2 ..> Pascal : Dependency
namespace Core{
        class ISolveFor2
}
ISolveFor4 ..> Pascal : Dependency
namespace Core{
        class ISolveFor4
}
Kelvin ..> Pascal : Dependency
namespace NQoLBasicUnits{
        class Kelvin
}
Mol -- Pascal : Link
namespace NQoLUnits{
        class Mol
}
ISolveFor3 ..> Pascal : Dependency
namespace Core{
        class ISolveFor3
}
Dimension ..> Pascal : Dependency
namespace NQoLBasicUnits{
        class Dimension
}
```


-------------------------------------

```mermaid
classDiagram
namespace NQoLUnits{
class Joule
}
IEnergy ..> Joule : Dependency
namespace NQoLUnits{
        class IEnergy
}
IFloat ..> Joule : Dependency
namespace Core{
        class IFloat
}
IValue1 ..> Joule : Dependency
namespace Core{
        class IValue1
}
IInterface ..> Joule : Dependency
namespace Core{
        class IInterface
}
IExtendedEquality1 ..> Joule : Dependency
namespace Core{
        class IExtendedEquality1
}
IDimension ..> Joule : Dependency
namespace NQoLBasicUnits{
        class IDimension
}
IDimensionallyEquivalent2 ..> Joule : Dependency
namespace Core{
        class IDimensionallyEquivalent2
}
Torque -- Joule : Link
namespace NQoLUnits{
        class Torque
}
IMetricSystemFloats ..> Joule : Dependency
namespace NQoLBasicUnits{
        class IMetricSystemFloats
}
IMetricSystem ..> Joule : Dependency
namespace NQoLBasicUnits{
        class IMetricSystem
}
INewWithValue2 ..> Joule : Dependency
namespace Core{
        class INewWithValue2
}
ElectronVolt -- Joule : Link
namespace NQoLUnits{
        class ElectronVolt
}
ISolveFor2 ..> Joule : Dependency
namespace Core{
        class ISolveFor2
}
Watt -- Joule : Link
namespace NQoLUnits{
        class Watt
}
Second ..> Joule : Dependency
namespace NQoLBasicUnits{
        class Second
}
Volt -- Joule : Link
namespace NQoLUnits{
        class Volt
}
Charge ..> Joule : Dependency
namespace NQoLUnits{
        class Charge
}
MagneticMoment -- Joule : Link
namespace NQoLUnits{
        class MagneticMoment
}
Tesla ..> Joule : Dependency
namespace NQoLUnits{
        class Tesla
}
Henry ..> Joule : Dependency
namespace NQoLUnits{
        class Henry
}
Ampere2 ..> Joule : Dependency
namespace NQoLUnits{
        class Ampere2
}
Weber ..> Joule : Dependency
namespace NQoLUnits{
        class Weber
}
Ampere ..> Joule : Dependency
namespace NQoLUnits{
        class Ampere
}
Pascal -- Joule : Link
namespace NQoLUnits{
        class Pascal
}
Volume -- Joule : Link
namespace NQoLBasicUnits{
        class Volume
}
HeatCapacity -- Joule : Link
namespace NQoLUnits{
        class HeatCapacity
}
Kelvin -- Joule : Link
namespace NQoLBasicUnits{
        class Kelvin
}
Meter ..> Joule : Dependency
namespace NQoLBasicUnits{
        class Meter
}
Newton ..> Joule : Dependency
namespace NQoLUnits{
        class Newton
}
Dimension ..> Joule : Dependency
namespace NQoLBasicUnits{
        class Dimension
}
AbstractUnit ..> Joule : Dependency
namespace Core{
        class AbstractUnit
}
Gray ..> Joule : Dependency
namespace Core{
        class Gray
}
Kg -- Joule : Link
namespace NQoLUnits{
        class Kg
}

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