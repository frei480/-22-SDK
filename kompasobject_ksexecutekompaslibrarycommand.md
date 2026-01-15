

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksExecuteKompasLibraryCommand - Выполнить команду библиотеки | Scroll [ [ [ ](kompasobject_ksexecutekompaslibrarycommandex.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksexecutekompascommand.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md).

Синтаксис Automation:

long ksExecuteKompasLibraryCommand (long libId, long command);

Входные параметры:

| libId | \- уникальный номер библиотеки, полученный при выполнении [ksAttachKompasLibrary,](kompasobject_ksattachkompaslibrary.md) |
| --- | --- |
| command | \- номер команды из библиотеки. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

В отличии от функции [ksExecuteLibraryCommand](kompasobject_ksexecutelibrarycommand.md) выполняется команда у подключенной ранее библиотеки. ksExecuteLibraryCommand - подключает библиотеку, выполняет команду, если защита позволяет и отключает библиотеку.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |