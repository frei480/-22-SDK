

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) Интерфейс ksModelObjectNotify | Scroll [ [ [ ](ksmodelobjectnotify_events.md "К следующему разделу")](sobutiy.md "На уровень выше")](kslibrarymanagernotify_tryexecute.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс событий для объектов документа-модели.

Описание:

Позволяют контролировать состояние объектов документа - модели.

В Automation источником событий для подписки на данный интерфейс являются объекты [IModelObject](imodelobject.md) (события генерируются только для этого объекта) или коллекции объектов 3D [IModelObjects](imodelobjects.md) (события генерируются для всех объектов данной коллекции).

В процессе обработки события можно получить дополнительную информацию о редактировании объекта при помощи интерфейса [IModelObjectNotifyResult](imodelobjectnotifyresult.md).

В API 5 аналогом является Интерфейс событий объектов документа-модели [ksObject3DNotify](ksobject3dnotify.md), поэтому перечисления событий совпадают с перечислением событий для объектов документа-модели KsObject3DNotifyEnum.

Подразделы:

[ksModelObjectNotify - события ](ksmodelobjectnotify_events.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |