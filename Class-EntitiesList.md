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

> Функция **exec** - применяет метод одного элемента всем сущностям

## Перегрузка операторов для класса Entity:

> **__getitem__** - обращение к сущности по идентификатору