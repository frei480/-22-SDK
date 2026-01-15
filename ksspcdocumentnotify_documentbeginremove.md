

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейс событий документа-спецификации ksSpcDocumentNotify/ISpcDocumentNotify ](ksspcdocumentnotify.md) > [ISpcDocumentNotify - события ](ksspcdocumentnotify_events.md) DocumentBeginRemove - Начало удаления документа сборочного чертежа | Scroll [ [ [ ](ksspcdocumentnotify_documentremove.md "К следующему разделу")](ksspcdocumentnotify_events.md "На уровень выше")](ksspcdocumentnotify_documentbeginadd.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspcdocumentnotify.md)

Синтаксис Automation:

BOOL DocumentBeginRemove (BSTR docName);

Синтаксис COM:

BOOL DocumentBeginRemove (char * docName);

Входные параметры:

| docName | \- имя файла документа. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- удалить документ сборочного чертежа, |
| --- | --- |
| FALSE | \- удаление документа запрещено. |
  
Примечание:

Индекс метода задан в [перечислении событий документа-спецификации...](ksspcdocumentnotifyenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |