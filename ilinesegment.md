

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) Интерфейс ILineSegment | Scroll [ [ [ ](ilinesegment_props.md "К следующему разделу")](bb2333035.md "На уровень выше")](iline_y2.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс отрезка.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[ILineSegment](ilinesegment.md)

Описание:

Примечание:

1\. Интерфейс можно получить у коллекции отрезков, используя свойство [ILineSegments::LineSegment](ilinesegments_linesegment.md) или метод [ILineSegments::Add](ilinesegments_add.md).

2\. При создании отрезка можно использовать несколько типов построения:

2.1. по координатам (требуется задать координаты точек ([X1](ilinesegment_x1.md); [Y1](ilinesegment_y1.md)), ([X2](ilinesegment_x2.md); [Y2](ilinesegment_y2.md)).

2.2. По точке 1 ([X1](ilinesegment_x1.md); [Y1](ilinesegment_y1.md)), длине [Length](ilinesegment_length.md) и углу [Angle](ilinesegment_angle.md),-

По точке 2 ([X2](ilinesegment_x2.md); [Y2](ilinesegment_y2.md)), длине [Length](ilinesegment_length.md) и углу [Angle](ilinesegment_angle.md) относительно точки 1.

3\. После задания параметров отрезка требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

4\. При изменении параметров зависимые параметры пересчитываются после вызова метода [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

[ILineSegment - свойства ](ilinesegment_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |