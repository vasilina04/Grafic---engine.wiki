## Инициализация class EventSystem

```python
e = EventSystem()
``` 

***

Для которого определены следующие параметры:
* events(dict[str: list[Callable]]) - таблица информации о событиях.

## Методы реализованные для class EventSystem
> Функция **add** - метод, добавляющий в систему событий новое событие

```python
events = EventSystem()
events.add("ev")
```

>Функция **remove** - метод, удаляющий в систему событий новое событие

```python
events = EventSystem()
events.add("ev")
events.remove("ev")
```

> Функция **handle** - метод, добавляющий функцию-обработчик в массив функций для заданного имени события


```python
events = EventSystem()
events.add("ev")
events.handle("ev", lambda x: x)
```

>Функция **remove_handled** - метод, удаляющий функцию-обработчик в массив функций для заданного имени события


```python
events = EventSystem()
events.add("ev")
fun = lambda x: x
events.handle("ev", fun)
events.remove_handled("ev", fun)
```

> Функция **trigger** - метод, вызывающий в пространстве событий все функции-обработчик для заданного имени события с переданным аргументом
``` python
events = EventSystem()
events.add("ev")
events.handle("ev", lambda x: x + 1)
result = events.trigger("ev", 1)
```
> Функция **get_handled** - метод, возвращающий все функции-обработчики для заданного события

```python
handlers = events.get_handled("ev")
```
## Перегрузка операторов 

> **__getitem__** - возвращает все функции-обработчики для заданного события