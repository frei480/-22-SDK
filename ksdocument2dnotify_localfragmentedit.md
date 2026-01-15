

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейсы событий графического документа ksDocument2DNotify/ IDocument2DNotify ](ksdocument2dnotify.md) > [IDocument2DNotify - события ](ksdocument2dnotify_events.md) LocalFragmentEdit - Редактирование локального фрагмента | Scroll [ [ [ ](ksdocument2dnotify_rebuild.md "К следующему разделу")](ksdocument2dnotify_events.md "На уровень выше")](ksdocument2dnotify_choiceproperty.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2dnotify.md)

Синтаксис Automation:

BOOL LocalFragmentEdit (LPDISPATCH newDoc, BOOL newFrw);

Синтаксис COM:

BOOL LocalFragmentEdit (long newDoc, BOOL newFrw);

Входные параметры:

| newDoc | \- указатель на интерфейс документа, в котором создаётся локальный фрагмент, |
| --- | --- |
| newFrw | \- TRUE - при создании нового фрагмента, \- FALSE – при редактировании. |
  
Возвращаемое значение:

|  | \- не используется. |
| --- | --- |
  
Примечание:

Индекс метода задан в [перечислении событий графического документа..](ksdocument2dnotifyenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |