# Инициализация класса CordinateSystem

``` python
p = Point([1, 2, 3])
vs = VectorSpace([Vector([1, 0, 0]), Vector([0, 1, 0]), Vector([0, 0, 1])])
coordinatesystem = CoordinateSystem(p, vs)
```

***

Для которого определены следующие параметры:
* point - точка начала отсчета
* Vectorspace - векторное пространство
