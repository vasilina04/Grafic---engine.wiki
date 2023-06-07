**GameCamera**- класс наследуемый от GameObject

## Инициализация class GameCamera
```python
game = Game(cs, a)
game_camera = game.get_camera_class()
point = Point([0, 0, 0])
fov = 120.0
drawdist = 50.0
position = Point([0, 2, 4])
camera = game_camera(drawdist, fov, position)
```
***

Для которого определены следующие параметры:
* fov - горизонтальный угол обзора объекта
* vfov - вертикальный угол обзора объекта
* draw_distance- дистанция прорисовки
* look_at - точка обзора

## Методы реализованные для класса GameCamera:
> Функция **get_rays_matrix** - метод с помощью которого получаются все возможные лучи