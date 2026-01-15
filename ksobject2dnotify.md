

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) Интерфейс событий объектов графических документов ksObject2DNotify/ IObject2DNotify | Scroll [ [ [ ](ksobject2dnotify_events.md "К следующему разделу")](eventscommon.md "На уровень выше")](ksdocument2dnotify_isnotifyprocess.md "К предыдущему разделу") |
| --- | --- |
  
| ksObject2DNotify | \- интерфейс Automation |
| --- | --- |
| IObject2DNotify | \- интерфейс COM |
  
Позволяют контролировать редактирование объектов графического документа.

В Automation источник событий для подписки [Object2DNotify](object2dnotify.md) можно получить при помощи метода [ksDocument2D::GetObject2DNotify](ksdocument2d_getobject2dnotify.md).

В СOM контейнером для подписки является указатель на графический документ.

Дополнительный параметр при подписке задает объекты, для которых предназначен данный интерфейс событий.

Таким параметром является либо [тип объекта](objtypes.md) (ALL_OBJ...AXISLINE_OBJ, VIEW_OBJ), либо указатель на объект.

Если задан тип объекта, события генерируются для всех объектов этого типа.

Если задан указатель на объект, события генерируются только для этого объекта.

Если задан тип объектов ALL_OBJ, события генерируются для всех объектов.

В процессе обработки события можно получить информацию о редактировании объекта при помощи интерфейса [IObject2DNotifyResult](ksobject2dnotifyresult.md) для COM или [ksObject2DNotifyResult](ksobject2dnotifyresult.md) для Automation.

В Automation получить интерфейс результата можно при помощи метода [ksDocument2D::GetObject2DNotifyResult](ksdocument2d_getobject2dnotifyresult.md).

В COM получить интерфейс результата можно при помощи экспортной функции [ksGetObject2DNotifyResult](ksgetobject2dnotifyresult.md).

Подразделы:

[IObject2DNotify - события ](ksobject2dnotify_events.md)

[ksObject2DNotify - методы ](ksobject2dnotify_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |