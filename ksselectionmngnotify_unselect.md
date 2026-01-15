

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейс событий менеджера выделенных объектов ksSelectionMngNotify/ISelectionMngNotify ](ksselectionmngnotify.md) > [ISelectionMngNotify - события ](ksselectionmngnotify_events.md) Unselect - Выделение с объекта снято | Scroll [ [ [ ](ksselectionmngnotify_unselectall.md "К следующему разделу")](ksselectionmngnotify_events.md "На уровень выше")](ksselectionmngnotify_select.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksselectionmngnotify.md)

Синтаксис Automation:

BOOL Unselect (VARIANT obj);

Синтаксис COM:

BOOL Unselect (VARIANT obj);

Входные параметры:

| obj | \- объект, с которого снято выделение. |
| --- | --- |
  
Возвращаемое значение:

|  | \- не используется. |
| --- | --- |
  
Примечание:

1\. Индекс метода задан в [перечислении событий менеджера выделенных объектов...](ksselectionmngnotifyenum.md).

2\. Объект, с которого снято выделение для графического документа: obj.vt = VT_I4, obj.lVal - reference объекта

3\. Объект, с которого снято выделение для документа-модели: obj.vt = VT_UNKNOWN, obj.punkVal - указатель на интерфейс объекта (объекты дерева - объекты, компоненты, сопряжения)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |