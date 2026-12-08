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