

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksKompasObjectNotify/IKompasObjectNotify ](kskompasobjectnotify.md) > [ksKompasObjectNotify - события ](kskompasobjectnotify_events.md) BeginCreate - Начало создания документа (до диалога выбора типа) | Scroll [ [ [ ](kskompasobjectnotify_begindragopenfiles.md "К следующему разделу")](kskompasobjectnotify_events.md "На уровень выше")](kskompasobjectnotify_beginconverttosaveprevious.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kskompasobjectnotify.md)

Синтаксис Automation:

BOOL BeginCreate (long docType);

Синтаксис COM:

BOOL BeginCreate (long docType);

Входные параметры:

| docName | \- тип документа, |
| --- | --- |
| 0 | \- если пользователь запросил диалог создания документа. |
  
Возвращаемое значение:

| TRUE | \- создать документ, |
| --- | --- |
| FALSE | \- создание документа запрещено. |
  
Примечание:

Источником события является интерфейс [KompasObject](kompasobject.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |