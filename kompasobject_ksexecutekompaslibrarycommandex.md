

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksExecuteKompasLibraryCommandEx - Выполнить команду библиотеки | Scroll [ [ [ ](kompasobject_ksexecutelibrarycommand.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksexecutekompaslibrarycommand.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md)

Синтаксис Automation:

long ksExecuteKompasLibraryCommandEx (long libId, long command, LPDISPATCH external);

Входные параметры:

| libId | \- уникальный номер библиотеки, полученный при выполнении [ksAttachKompasLibrary,](kompasobject_ksattachkompaslibrary.md) |
| --- | --- |
| command | \- номер команды из библиотеки, |
| external | \- указатель на интерфейс связи между библиотеками (приложениями). |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |