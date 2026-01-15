

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) Интерфейс IStraightAxis | Scroll [ [ [ ](istraightaxis_props.md "К следующему разделу")](bb2362006.md "На уровень выше")](icircleaxis_yc.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс прямой координационной оси.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IBuildingAxis](ibuildingaxis.md)

[IStraightAxis](istraightaxis.md)

Описание:

Интерфейс позволяет получать и изменять свойства прямой строительной оси.

Примечание:

1\. Получить интерфейс строительной оси можно, используя методы коллекции строительных осей [IBuildingAxes::BuildingAxis](ibuildingaxes_buildingaxis.md), [IBuildingAxes::Add](ibuildingaxes_add.md).

2\. При создании прямой оси можно использовать несколько типов построения:

2.1. по координатам (требуется задать координаты точек [X1](istraightaxis_x1.md); [Y1](istraightaxis_y1.md), [X2](istraightaxis_x2.md); [Y2](istraightaxis_y2.md)).

2.2. По точке 1 ([X1](istraightaxis_x1.md); [Y1](istraightaxis_y1.md)), длине [Length](istraightaxis_length.md) и углу [Angle](istraightaxis_angle.md),

2.3. По точке 2 ([X2](istraightaxis_x2.md); [Y2](istraightaxis_y2.md)), длине [Length](istraightaxis_length.md) и углу [Angle](istraightaxis_angle.md) относительно точки 1.

3\. После задания параметров оси требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

4\. При изменении параметров зависимые параметры пересчитываются после вызова метода [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

[IStraightAxis - свойства ](istraightaxis_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |