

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейс событий объектов графических документов ksObject2DNotify/ IObject2DNotify ](ksobject2dnotify.md) > [IObject2DNotify - события ](ksobject2dnotify_events.md) DestroyObject - Завершение удаления объекта | Scroll [ [ [ ](ksobject2dnotify_endprocess.md "К следующему разделу")](ksobject2dnotify_events.md "На уровень выше")](ksobject2dnotify_delete.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksobject2dnotify.md)

Синтаксис Automation:

BOOL DestroyObject (long objRef);

Синтаксис COM:

VARIANT_BOOL DestroyObject( VARIANT Objects );

Входные параметры:

| objRef | \- указатель на объект или группу объектов. |
| --- | --- |
  
Возвращаемое значение:

|  | \- не используется. |
| --- | --- |
  
Примечание:

1\. Индекс метода задан в перечислении событий объектов графических документов [ksObject2DNotifyEnum](ksobject2dnotifyenum.md).

2\. Разрушить объекты можно см. описание [ksDocument2D::ksDestroyObjects](ksdocument2d_ksdestroyobjects.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |