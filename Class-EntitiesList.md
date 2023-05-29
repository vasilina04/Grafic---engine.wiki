**EntitiesList**- класс списка сущностей в игровом движке

## Инициализация class EntityList
```python
entitylist = EntitiesList()
```
***

Для которого определены следующие параметры:
* entities(list)- список сущностей

## Функции для класса EntityList:

> Функция **append** - добавляет сущность в список
```python
entity1 = Entity(cs) 
a = EntitiesList()
a.append(entity1)
```

> Функция **remove** - удаляет сущность из списка
```python
entity1 = Entity(cs) 
a = EntitiesList()
a.remove(entity1)
```


> Функция **get** - возращает сущность по заданному идентификатору, если она существует в списке
```python
res = a.get(Identifier(id))
```

> Функция **exec** - применяет метод одного элемента всем сущностям
```python
a = EntitiesList()
a.append(entity1)
a.append(entity2)
prop = "Coordinate"
val = Point([1, 0, 0])
a.exec(Entity.set_property, prop, val)
```

## Перегрузка операторов для класса Entity:

> **__getitem__** - обращение к сущности по идентификатору