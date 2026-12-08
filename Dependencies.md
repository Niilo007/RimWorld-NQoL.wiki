 ```mermaid
classDiagram
namespace NQoLUnits{
class Second
}
Dimension <.. Second : Dependency
namespace NQoLUnits{
class Dimension
}
Hertz -- Second : Link
namespace NQoLUnits{
class Hertz
}
AngularVelocity_ <.. Second : Dependency
namespace Core{
class AngularVelocity_
}
Degrees <.. Second : Dependency
namespace Core{
class Degrees
}
ITime <.. Second : Dependency
namespace Core{
class ITime
}
Second2 <.. Second : Dependency
namespace NQoLUnits{
class Second2
}
OhmO -- Second : Link
namespace NQoLUnits{
class OhmO
}
Farad -- Second : Link
namespace NQoLUnits{
class Farad
}
MassFlow -- Second : Link
namespace NQoLUnits{
class MassFlow
}
Kg -- Second : Link
namespace NQoLUnits{
class Kg
}
Acceleration -- Second : Link
namespace NQoLUnits{
class Acceleration
}
Speed -- Second : Link
namespace NQoLUnits{
class Speed
}
```



----------------------------------------------------------------------------

 ```mermaid
classDiagram
namespace Geometry2D{
class Point2D
}
Direction -- Point2D : Link
namespace Core{
class Direction
}
Degrees <.. Point2D : Dependency
namespace Core{
class Degrees
}
Line2D -- Point2D : Link
namespace Geometry2D{
class Line2D
}
IPoint2D -- Point2D : Link
namespace Core{
class IPoint2D
}
Vector2Float -- Point2D : Link
namespace Core{
class Vector2Float
}
VerticalLine -- Point2D : Link
namespace Geometry2D{
class VerticalLine
}
CoordinateContext <.. Point2D : Dependency
namespace Core{
class CoordinateContext
}
HorizontalLine -- Point2D : Link
namespace Geometry2D{
class HorizontalLine
}
IVector21 <.. Point2D : Dependency
namespace Core{
class IVector21
}
Point3D -- Point2D : Link
namespace Core{
class Point3D
}

namespace Core{
class Direction
}
CoordinateContext <.. Direction : Dependency
namespace Core{
class CoordinateContext
}
Degrees -- Direction : Link
namespace Core{
class Degrees
}
namespace Geometry2D{
class Point2D
}
IPoint2D -- Direction : Link
namespace Core{
class IPoint2D
}
Point3D -- Direction : Link
namespace Core{
class Point3D
}
IPoint3D -- Direction : Link
namespace Core{
class IPoint3D
}
IVector31 <.. Direction : Dependency
namespace Core{
class IVector31
}
IVector21 <.. Direction : Dependency
namespace Core{
class IVector21
}
Vector3Float -- Direction : Link
namespace Core{
class Vector3Float
}
Vector2Float -- Direction : Link
namespace Core{
class Vector2Float
}
```


----------

 ```mermaid
classDiagram
Dimension <.. Newton : Dependency
AbstractUnit <.. Newton : Dependency
Force -- Newton : Link
Vector3Float <.. Newton : Dependency
Vector2Float <.. Newton : Dependency
Direction <.. Newton : Dependency
Meter -- Newton : Link
Stiffness -- Newton : Link
Torque -- Newton : Link
Pascal <.. Newton : Dependency
Area -- Newton : Link
Kg -- Newton : Link
Acceleration -- Newton : Link
ElectricField_EField <.. Newton : Dependency
Charge <.. Newton : Dependency
Permeability -- Newton : Link
Ampere2 <.. Newton : Dependency

Newton -- Force : Link
Dimension <.. Force : Dependency
Direction <.. Force : Dependency
AbstractUnitVector <.. Force : Dependency
Point2D <.. Force : Dependency
AccelerationVector <.. Force : Dependency
Kg <.. Force : Dependency
Point3D <.. Force : Dependency
IPoint3D <.. Force : Dependency
IPoint2D <.. Force : Dependency
IVector31 <.. Force : Dependency
IVector21 <.. Force : Dependency
Vector2Float <.. Force : Dependency
```

-----------

 ```mermaid
classDiagram
UnOrderedList1 <.. Tree1 : Dependency
Node -- Tree1 : Link
IListInterface1 <.. Tree1 : Dependency
DisplayMode <.. Tree1 : Dependency

HashList1 -- Node : Link
IListInterface1 -- Node : Link
IReadOnlyListInterface1 <.. Node : Dependency
IReadOnlyListInterface1 <.. Node : Dependency
IReadOnlyListInterface1 <.. Node : Dependency
DisplayMode <.. Node : Dependency
FormatMode <.. Node : Dependency
DisplayModeFlags <.. Node : Dependency
```

----------

```mermaid
classDiagram
Direction -- Point2D : Link
Degrees <.. Point2D : Dependency
Line2D -- Point2D : Link
IPoint2D -- Point2D : Link
Vector2Float -- Point2D : Link
VerticalLine -- Point2D : Link
CoordinateContext <.. Point2D : Dependency
HorizontalLine -- Point2D : Link
IVector21 <.. Point2D : Dependency
Point3D -- Point2D : Link
Direction -- Vector2Float : Link
Degrees <.. Vector2Float : Dependency
Factor2 <.. Vector2Float : Dependency
Velocity -- Vector2Float : Link
IPoint2D <.. Vector2Float : Dependency
IVector21 <.. Vector2Float : Dependency
Direction <.. VerticalLine : Dependency
DrawParams <.. VerticalLine : Dependency
IPoint2D <.. VerticalLine : Dependency
Vector2Float <.. VerticalLine : Dependency
Line2D -- VerticalLine : Link
Degrees <.. VerticalLine : Dependency
CoordinateContext <.. VerticalLine : Dependency
ILine2D <.. VerticalLine : Dependency
Direction <.. Line2D : Dependency
Vector2Float <.. Line2D : Dependency
Degrees <.. Line2D : Dependency
DrawParams <.. Line2D : Dependency
CoordinateContext <.. Line2D : Dependency
IPoint2D -- Line2D : Link
ILine2D -- Line2D : Link
HorizontalLine -- Line2D : Link
```

------------

```mermaid
classDiagram
Point2D  <.. Rectangle : Dependency
Point2D  <.. Square: Dependency
Point2D  <.. HorizontalLine: Dependency
Point2D  <.. VerticalLine: Dependency
Point2D -- Line2D : Link
Point2D -- Vector2Float: Link
HorizontalLine-- Line2D : Link
VerticalLine-- Line2D : Link
HorizontalLine-- VerticalLine: Link
Rectangle -- Square: Link
namespace NQualityOfLife{
namespace Types{
    class Vector2Float{
      float X
      float Y
    }
}
namespace Geometry{
    class Point2D {
      float x
      float y
    }
    class Line2D{
      Point2D a
      Point2D b
    }
    class HorizontalLine{
      Point2D _a
      Point2D _b
    }
    class VerticalLine{
      Point2D _a
      Point2D _height
    }
    class Rectangle {
      float height
      float width
      Point2D position
    }
    class Square{
      Point2D position
      float sideLength
    }
}
}
```