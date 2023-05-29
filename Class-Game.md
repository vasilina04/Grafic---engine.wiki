**Game**- класс игры с базовой информацией

## Инициализация class Game
```python
point = Point([[0], [1], [0]])
vecspace = VectorSpace([Vector([1, 0, 0]), Vector([0, 1, 0]), Vector([0, 0, 1])])
cs = CoordinateSystem(point, vecspace)
entity = Entity(cs)
enlist = EntitiesList([entity])
point2 = Point([1, 2, 3])
cs2 = CoordinateSystem(point2, vecspace)
a = Game(cs2, enlist)
```
***

Для которого определены следующие параметры:
* cs - система координат 
* entities - список сущностей


## Функции для класса Game:

> Функция **run** - запуск игры

> Функция **update** - обновление игры

> Функция **exit** - выход из игры

> Функция **get_entity_class** - создает и передает игровой класс сущностей с заданной системой координат
```python
game = Game(cs, enlist)
game1 = game.get_entity_class()
```

> Функция **get_ray_class** - создает и передает игровой класс луча с заданной системой координат
```python
game = Game(cs, enlist)
game1 = game.get_ray_class()
```