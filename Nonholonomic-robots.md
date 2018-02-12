## Проблема
MoveIt не умеет работать с неголономными роботами, например, с колесными роботами (differential drive mobile robots), траектории движений которых имеют физические ограничения -- автомобиль не может двигаться боком. 

## Идея
MoveIt использует планировщики OMPL и поддерживает добавление своих собственных. OMPL нормально работает с такими системами. Таким образом, можно MoveIt подсунуть свой собственный планировщик

## Решение
Как подсунуть MoveIt свой планировщик?!

###
Ссылки:
[Google Groups: Moveit for non holonomic mobile base in 2D](https://groups.google.com/forum/#!topic/moveit-users/NNvRNHeiYrw)

[Google Groups: Steps to Including Your Own Planner in Moveit](https://groups.google.com/forum/#!topic/moveit-users/3Q1lTiLqujM)

[Google Groups: Adding a new planner through OMPL in MoveIt.](https://groups.google.com/forum/#!topic/moveit-users/Hm0Ah-ABeKI)