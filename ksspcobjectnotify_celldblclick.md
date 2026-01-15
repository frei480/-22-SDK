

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейс событий объекта спецификации ksSpcObjectNotify/ISpcObjectNotify ](ksspcobjectnotify.md) > [ksSpcObjectNotify - события ](ksspcobjectnotify_events.md) CellDblClick - Двойной щелчок в ячейке | Scroll [ [ [ ](ksspcobjectnotify_changecurrent.md "К следующему разделу")](ksspcobjectnotify_events.md "На уровень выше")](ksspcobjectnotify_cellbeginedit.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspcobjectnotify.md)

Синтаксис Automation:

BOOL StampCellDblClick (long objRef, long number);

Синтаксис COM:

BOOL StampCellDblClick (long objRef, long number);

Входные параметры:

| objRef | \- указатель на объект, |
| --- | --- |
| number | \- номер ячейки. |
  
Возвращаемое значение:

| TRUE | \- обработать двойной щелчок, |
| --- | --- |
| FALSE | \- обработка двойного щелчка запрещена. |
  
Примечание:

Индекс метода задан в [перечислении событий объекта спецификации...](ksspcobjectnotifyenum.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |