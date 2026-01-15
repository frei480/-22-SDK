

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IMultiTextLeader ](imultitextleader.md) > [IMultiTextLeader - методы ](imultitextleader_methods.md) DeleteBranch - Удалить ответвление | Scroll [ [ [ ](iunitmarking.md "К следующему разделу")](imultitextleader_methods.md "На уровень выше")](imultitextleader_addbranchbypoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imultitextleader.md)

Синтаксис Automation:

BOOL DeleteBranch( long index );

Синтаксис COM:

HRESULT DeleteBranch( long Index,

VARIANT_BOOL * Result );

Входные параметры:

| index | \- индекс удаляемого ответвления. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- ответвление удалено, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Значения координат пересчитываются в зависимости от текущей системы координат для объекта, задаваемой параметром [IDrawingObject::DrawingObjectParamType](idrawingobject_drawingobjectparamtype.md).

2\. Если index = -1, ответвление добавляется в конец массива ответвлений.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |