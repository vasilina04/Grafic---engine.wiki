**Ray** - класс луча игрового движка

## Инициализация class Ray
```python
basis = VectorSpace([Vector([1, 0, 0]), Vector([0, 1, 0]), Vector([0, 0, 1])])
point = Point([0, 0, 0])
coordinate = CoordinateSystem(point, basis)
vector = Vector([1, 1, 1])
ray = Ray(coordinate, point, vector)
```
***

Для которого определены следующие параметры:
* cs - система координат CoordinateSystem
* pt - начальная точка для луча Point
* direction - направление луча Vector
