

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейс событий основной надписи графического документа ksStampNotify/IStampNotify ](ksstampnotify.md) > [IStampNotify - события ](ksstampnotify_stampevents.md) StampCellBeginEdit - Начало редактирования в ячейке штампа | Scroll [ [ [ ](ksstampnotify_stampcelldblclick.md "К следующему разделу")](ksstampnotify_stampevents.md "На уровень выше")](ksstampnotify_stampbeginclearcells.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksstampnotify.md)

Синтаксис Automation:

BOOL StampCellBeginEdit (long number);

Входные параметры:

| Number | \- номер редактируемой ячейки. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- редактировать ячейку, |
| --- | --- |
| FALSE | \- редактирование ячейки запрещено. |
  
Синтаксис COM:

BOOL StampCellBeginEdit (long number);

Входные параметры:

| Number | \- номер редактируемой ячейки. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- редактировать ячейку, |
| --- | --- |
| FALSE | \- редактирование ячейки запрещено. |
  
Примечание:

Индекс события задан в [перечислении событий штампа...](ksstampnotifyenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |