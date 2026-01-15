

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейс событий документа; работа с файлом ksDocumentFileNotify/IDocumentFileNotify ](ksdocumentfilenotify.md) > [ksDocumentFileNotify/IDocumentFileNotify - события ](ksdocumentfilenotify_events.md) CloseDocument - Документ закрыт | Scroll [ [ [ ](ksdocumentfilenotify_deactivate.md "К следующему разделу")](ksdocumentfilenotify_events.md "На уровень выше")](ksdocumentfilenotify_beginsavedocument.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocumentfilenotify.md)

Синтаксис Automation:

BOOL CloseDocument();

Синтаксис COM:

BOOL CloseDocument();

Возвращаемое значение:

|  | \- не используется. |
| --- | --- |
  
Примечание:

1\. Индекс события задан в [перечислении событий документа...](ksdocumentfilenotifyenum.md).

2\. В Automation источником событий для подписки на данный интерфейс являются объекты:

•[ksDoсument2D](ksdocument2d.md)[ (чертеж, фрагмент),](ksdocument2d.md)

•[ksSpcDocument](ksspcdocument.md) (спецификация),

•[ksDocumentTxt](ksdocumenttxt.md) (текстовый документ),

•[ksDocument3D](ksdocument3d.md) (документ-модель).

3\. В СOM источником для подписки на данный интерфейс является указатель на документ.

4\. При обработке данного события необходимо отписаться от всех событий, связанных с закрываемым документом. Библиотека должна сама следить за отпиской событий.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |