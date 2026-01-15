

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) Интерфейс ksDrawingObjectNotify/IDrawingObjectNotify | Scroll [ [ [ ](bo1866135.md "К следующему разделу")](sobutiy.md "На уровень выше")](ksdocumentframenotify_showocxtree.md "К предыдущему разделу") |
| --- | --- |
  
| ksDrawingObjectNotify | \- интерфейс Automation |
| --- | --- |
  
Интерфейс событий для графического объекта.

Позволяет контролировать состояние объектов графического документа.

В Automation источником событий для подписки на данный интерфейс являются объекты [IDrawingObject](idrawingobject.md) \- базового интерфейса для графических объектов (события генерируются только для этого объекта) или коллекции объектов 2D [IDrawingObjects](idrawingobjects.md) (события генерируются для всех объектов данной коллекции).

Для получения указателей на документ и объект можно использовать свойство [IKompasAPIObject::Reference](ikompasapiobject_reference.md).

В API5 аналогом является интерфейс событий объектов графических документов [ksObject2DNotify](ksobject2dnotify.md), поэтому перечисления событий совпадают с перечислением событий для объектов графических документов [KsObject2DNotifyEnum](ksobject2dnotifyenum.md).

В процессе обработки события можно получить дополнительную информацию о редактировании объекта при помощи интерфейса [ksObject2DNotifyResult](ksobject2dnotifyresult.md), который можно получить при помощи метода [IKompasDocument2D::GetDrawingObjectNotifyResult](ikompasdocument2d_getdrawingobjectnotifyresult.md).

Подразделы:

[ksDrawingObjectNotify - события ](bo1866135.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |