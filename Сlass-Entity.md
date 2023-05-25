**Entity**- класс, создающий сущность в заданной системе координат

## Инициализация class Entity
```python
basis = VectorSpace([Vector([1, 0, 0]), Vector([0, 1, 0]), Vector([0, 0, 1])])
point = Point([0, 0, 0])
coordinate = CoordinateSystem(point, basis)
entity = Entity(coordinate)
```
***

Для которого определены следующие параметры:
* cs - система координат 
* identifier - идентификатор сущности
* properties - таблица свойств сущности

## Функции для класса Entity:

> Функция **set_property** - устанавливает свойства для сущности

> Функция **get_property** - устанавливает свойства для сущности

> Функция **remove_property** - удаляет свойства сущности