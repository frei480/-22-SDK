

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейс событий объектов графических документов ksObject2DNotify/ IObject2DNotify ](ksobject2dnotify.md) > [IObject2DNotify - события ](ksobject2dnotify_events.md) BeginDestroyObject - Начало разрушения объекта | Scroll [ [ [ ](ksobject2dnotify_beginmove.md "К следующему разделу")](ksobject2dnotify_events.md "На уровень выше")](ksobject2dnotify_begindelete.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksobject2dnotify.md)

Синтаксис Automation:

VARIANT_BOOL BeginDestroyObject( long objRef );

Синтаксис COM:

BOOL BeginDestroyObject( long objRef );

Входные параметры:

| objRef | \- указатель на объект или группу объектов. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- разрушить объект, |
| --- | --- |
| FALSE | \- разрушение объекта запрещено. |
  
Примечание:

Индекс метода задан в перечислении событий объектов графических документов [ksObject2DNotifyEnum](ksobject2dnotifyenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |