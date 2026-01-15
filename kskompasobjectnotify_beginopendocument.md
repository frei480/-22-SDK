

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksKompasObjectNotify/IKompasObjectNotify ](kskompasobjectnotify.md) > [ksKompasObjectNotify - события ](kskompasobjectnotify_events.md) BeginOpenDocument - Начало открытия документа | Scroll [ [ [ ](kskompasobjectnotify_beginopenfile.md "К следующему разделу")](kskompasobjectnotify_events.md "На уровень выше")](kskompasobjectnotify_begindragopenfiles.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kskompasobjectnotify.md)

Синтаксис Automation:

BOOL BeginOpenDocument (BSTR docName);

Входные параметры:

| docName | \- имя файла документа. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- открыть документ, |
| --- | --- |
| FALSE | \- не открывать документ. |
  
Синтаксис COM:

BOOL BeginOpenDocument (char * docName);

Входные параметры:

| docName | \- имя файла документа. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- открыть документ, |
| --- | --- |
| FALSE | \- не открывать документ. |
  
Примечание:

1\. Источником события является интерфейс [KompasObject](kompasobject.md).

2\. Индекс события задан в [перечислении событий приложения...](kskompasobjectnotifyenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |