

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IMultiTextLeader ](imultitextleader.md) > [IMultiTextLeader - методы ](imultitextleader_methods.md) AddBranch - Добавить ответвление | Scroll [ [ [ ](imultitextleader_addbranchbypoint.md "К следующему разделу")](imultitextleader_methods.md "На уровень выше")](imultitextleader_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imultitextleader.md)

Синтаксис Automation:

BOOL AddBranch( long index,

VARIANT Points );

Синтаксис COM:

HRESULT AddBranch( long index,

VARIANT Points,

BOOL * Result );

Входные параметры:

| index | \- индекс, с которым добавляется ответвление, |
| --- | --- |
| Points | \- массив SafeArray координат точек. |
  
Возвращаемое значение:

| TRUE | \- ответвление добавлено, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Координаты точек в массиве лежат в следующей последовательности: x0, y0, x1, y1, ...xi, yi.

2\. Значения координат пересчитываются в зависимости от текущей системы координат для объекта, задаваемой параметром [IDrawingObject::DrawingObjectParamType](idrawingobject_drawingobjectparamtype.md).

3\. Если index = -1, ответвление добавляется в конец массива ответвлений.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |