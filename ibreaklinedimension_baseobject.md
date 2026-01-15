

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) > [Интерфейс IBreakLineDimension ](ibreaklinedimension.md) > [IBreakLineDimension - свойства ](ibreaklinedimension_props.md) BaseObject - Опорный объект | Scroll [ [ [ ](ibreaklinedimension_shelfx.md "К следующему разделу")](ibreaklinedimension_props.md "На уровень выше")](ibreaklinedimension_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibreaklinedimension.md)

Тип данных: интерфейс [IDrawingObject](idrawingobject.md)

Синтаксис Automation:

| BaseObject = Object.BaseObject | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.BaseObject = BaseObject | Установить свойство ([* ](1.md)) |
| BaseObject = Object.GetBaseObject() | Получить свойство ([**](2.md)) |
| Object.SetBaseObject( BaseObject ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_BaseObject( &BaseObject ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.put_BaseObject( BaseObject ) | Установить свойство ([* ](1.md)) |
  
Примечание:

1\. Если при создании размера задать опорный объект, то координаты центра [IBreakLineDimension::X1](ibreaklinedimension_o1.md), [IBreakLineDimension::Y1](ibreaklinedimension_y1.md), [IBreakLineDimension::X2](ibreaklinedimension_x2.md), [IBreakLineDimension::Y2](ibreaklinedimension_y2.md) задавать не нужно. Данные свойства будут получены с исходного объекта.

В качестве опорного объекта может использоваться отрезок.

2\. Чтобы разорвать связь с объектом, нужно установить значение свойства BaseObject, равное NULL.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |