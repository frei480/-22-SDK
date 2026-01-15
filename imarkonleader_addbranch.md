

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IMark ](imark.md) > [IMark - свойства ](imark_props.md) > [Y - Координата точки привязки марки по Y ](imark_y.md) > [Интерфейс IMarkOnLeader ](imarkonleader.md) > [IMarkOnLeader - методы ](imarkonleader_methods.md) AddBranch - Добавить ответвление | Scroll [ [ [ ](imarkonleader_addbranchbypoint.md "К следующему разделу")](imarkonleader_methods.md "На уровень выше")](imarkonleader_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imarkonleader.md)

Синтаксис Automation:

BOOL AddBranch( long Index,

BOOL Begin,

VARIANT Points );

Синтаксис COM:

HRESULT AddBranch( long Index,

BOOL Begin,

VARIANT Points,

BOOL * Result );

Входные параметры:

| index | \- индекс, с которым добавляется ответвление, |
| --- | --- |
| Begin | \- признак начала ответвления TRUE - от начала полки, FALSE - от конца полки, |
| Points | \- массив SafeArray координат точек. |
  
Возвращаемое значение:

| TRUE | \- ответвление добавлено, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Координаты точек в массиве лежат в следующей последовательности: x0, y0, x1, y1, ...xi, yi.

2\. Значения координат зависят от текущей системы координат для объекта, задаваемой параметром [IDrawingObject::DrawingObjectParamType](idrawingobject_drawingobjectparamtype.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |