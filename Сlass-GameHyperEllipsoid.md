## Инициализация class GameHyperEllipsoid

```python
game_hyperellips = Mygame.get_hyperellipsoid()
vec = Vector([[1, 2, 3]])
point = Point([0, 0, 0])
semiaxes = [1, 2, 1]
a = get_hyperelipse(point, vec, semiaxes) 
``` 
***

Для которого определены следующие параметры:
* position - положение в системе координат, точка
* normal - вектор нормали к гиперплоскости
* semiaxes - n-полуосей


## Методы реализованные для class GameHyperEllipsoid
> Функция **planar_rotate** - повернуть нормаль гиперэллипс в пространстве

>Функция **rotate_3d** - поворот трехмерной гиперэллипс на заданные углы

> Функция **intersection_distance** - метод нахождения расстояния от начала луча до точки пересечения плоскости и луча
