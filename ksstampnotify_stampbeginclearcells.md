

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы событий API5 ](af1881424.md) > [События в КОМПАС Общие сведения ](eventscommon.md) > [Интерфейс событий основной надписи графического документа ksStampNotify/IStampNotify ](ksstampnotify.md) > [IStampNotify - события ](ksstampnotify_stampevents.md) StampBeginClearCells - Начало очистки ячейки штампа | Scroll [ [ [ ](ksstampnotify_stampcellbeginedit.md "К следующему разделу")](ksstampnotify_stampevents.md "На уровень выше")](ksstampnotify_endeditstamp.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksstampnotify.md)

Синтаксис Automation:

BOOL StampBeginClearCells(VARIANT numbers);

Входные параметры:

| numbers | \- список очищаемых ячеек. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- редактировать ячейку, |
| --- | --- |
| FALSE | \- редактирование ячейки запрещено. |
  
Синтаксис COM:

BOOL StampBeginClearCells(VARIANT numbers);

Входные параметры:

| Number | \- список очищаемых ячеек. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- редактировать ячейку, |
| --- | --- |
| FALSE | \- редактирование ячейки запрещено. |
  
Примечание:

•Если очищается одна ячейка, то тип параметра numbers VT_I4.

•Если очищаются несколько ячеек, то передается массив SafeArray тип VT_ARRAY | VT_I4.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |