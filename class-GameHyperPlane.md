## Инициализация class GameHyperPlane

```python
game_hyperplane = Mygame.get_hyperplane()
vec = Vector([[1, 2, 3]])
point = Point([0, 0, 0])
a = get_hyperplane(point, vec) 
``` 
***

Для которого определены следующие параметры:
* position - положение в системе координат, точка
* normal - вектор нормали к гиперплоскости


## Методы реализованные для class GameHyperPlane
> Функция **planar_rotate** - повернуть нормаль гиперплоскости в пространстве

>Функция **rotate_3d** - поворот трехмерной гиперплоскости на заданные углы

> Функция **intersection_distance** - метод нахождения расстояния от начала луча до точки пересечения плоскости и луча
