## Идея
Из коробки MoveIt! планирование траекторий нескольких роботов не поддерживает, но поддерживает планирование траекторий нескольких конечностей одного робота. Но можно заставить MoveIt думать, что _N_ роботов - это _N_ конечностей единого робота и тогда все будет хорошо.

### Источники
[MoveIt! Users Google Group](https://groups.google.com/forum/#!topic/moveit-users/NZfk2PfnxWM): 

```
Multiple robots is not well supported in MoveIt! right now.

One way you can do it is to combine multiple robots into a single URDF file.  This way MoveIt! thinks about the robots as a single robot and will do the correct self collision checks.  You can attach the base link of each robot to a "dummy" world-attached link (typically with a floating or planar joint).  Obviously this is a bit of a hack, but if you need to use MoveIt with multiple robots this is one option that you can try.
```

## Представление робота
Описание робота задается в [URDF](http://wiki.ros.org/urdf). Это древовидное описание робота, где есть некоторый "base_link" - базовая связь, являющаяся корнем этого дерева.

В случае с произвольным количеством роботов, требуется создать фиктивный base_link, который будет родительским узлом для реального описания роботов. 

[Пример urdf](https://github.com/pro100kot/duckietown-moveit/blob/master/catkin_ws/src/duckietown_description/urdf/triplebot.urdf.xacro)

Представление в виде дерева (`urdf_to_graphiz`):

<img src="https://drive.google.com/uc?authuser=0&id=1CoYi55OaSYRLj0mHLTulfStxre4u9-Xc&export=download" width="370" height="275">

## Демо_1 - возможность планирования траекторий группы
Видео с планированием движения трех "роботов". В том числе с одним очень "нетривиальным" решением планировщика:

https://youtu.be/h6MN_CfbQE0

## Автоматическое генерирование модели
Скрипт генерирует по модели одного робота следующие данные, сохраняя их в заданный пакет:
- urdf модель "робота", состоящего из нескольких
- srdf описание этого робота
- ompl_planning.yaml - список доступных планировщиков
- fake_controllers.yaml

Для того, что бы изменения вступили в силу, надо заново загрузить модель:
```
roslaunch <packagename> planning_context.launch load_robot_description:=true
```
и перезапустить `move_group`:
```
roslaunch <packagename> move_group.launch
```

## Демо_2 - обновление модели робота

https://youtu.be/Ae_jeFz94dc

## TODO (Problems)
- Найти причину ошибки `[ERROR] [1518436358.333958696]: State monitor received invalid joint state (number of joint names does not match number of positions)`
- Найти причину ошибки `[ERROR] [1522855725.655154911]: Robot state publisher received an invalid joint state vector`
- Добавить описание координат роботов при генерации модели
- ???