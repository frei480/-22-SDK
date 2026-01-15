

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


| [API интерфейсов. Версия 7](applicate.md) > [Менеджер библиотек ](library_maneger.md) > [Интерфейс ILibraryManager ](ilibrarymanager.md) > [ILibraryManager - свойства ](ilibrarymanager_props.md) CurrentLibrary - Текущая прикладная библиотека | Scroll [ [ [ ](ilibrarymanager_documentslibraries.md "К следующему разделу")](ilibrarymanager_props.md "На уровень выше")](ilibrarymanager_activefoldercomment.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilibrarymanager.md)

Тип данных: указатель на интерфейс [IProceduresLibrary](iprocedureslibrary.md)

Синтаксис Automation:

| CurrentLibrary = iObject.CurrentLibrary | Получить свойство ([* ](1.md)) |
| --- | --- |
| CurrentLibrary = iObject.GetCurrentLibrary() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_CurrentLibrary (&CurrentLibrary) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Подключенными одновременно могут быть несколько библиотек, но текущей библиотекой может быть одна.

2\. Текущей является библиотека, у которой непосредственно выполняется команда или вызван обработчик события.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |