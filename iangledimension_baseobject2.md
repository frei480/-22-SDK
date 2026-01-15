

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) > [Интерфейс IAngleDimension ](iangledimension.md) > [IAngleDimension - свойства ](iangledimension_props.md) BaseObject2 - Второй опорный объект | Scroll [ [ [ ](iangledimension_dimensiontype.md "К следующему разделу")](iangledimension_props.md "На уровень выше")](iangledimension_baseobject1.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iangledimension.md)

Тип данных: интерфейс [IDrawingObject](idrawingobject.md)

Синтаксис Automation:

| BaseObject2 = Object.BaseObject2 | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.BaseObject2 = BaseObject2 | Установить свойство ([* ](1.md)) |
| BaseObject2 = Object.GetBaseObject2() | Получить свойство ([**](2.md)) |
| Object.SetBaseObject2( BaseObject2 ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_BaseObject2( &BaseObject2 ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.put_BaseObject2( BaseObject2 ) | Установить свойство ([* ](1.md)) |
  
Примечание:

Если при создании размера задать опорные объекты [IAngleDimension::BaseObject1](iangledimension_baseobject1.md), [IAngleDimension::BaseObject2](iangledimension_baseobject2.md), то координаты центра [IAngleDimension::Xc](iangledimension_xc.md), [IAngleDimension::Yc](iangledimension_yc.md), радиус [IAngleDimension::Radius](iangledimension_radius.md), [IAngleDimension::X1](iangledimension_x1.md), [IAngleDimension::Y1](iangledimension_y1.md), [IAngleDimension::X2](iangledimension_x2.md), [IAngleDimension::Y2](iangledimension_y2.md), задавать не нужно. Данные свойства будут получены с опорного объекта.

В качестве базовых объектов могут использоваться отрезки.

Чтобы разорвать связь с объектом, нужно установить значение свойства равным NULL.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |