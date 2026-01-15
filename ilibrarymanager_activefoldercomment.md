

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


| [API интерфейсов. Версия 7](applicate.md) > [Менеджер библиотек ](library_maneger.md) > [Интерфейс ILibraryManager ](ilibrarymanager.md) > [ILibraryManager - свойства ](ilibrarymanager_props.md) ActiveFolderComment - Комментарий активной папки | Scroll [ [ [ ](ilibrarymanager_currentlibrary.md "К следующему разделу")](ilibrarymanager_props.md "На уровень выше")](ilibrarymanager_activefolder.md "К предыдущему разделу") |
| --- | --- |
  
Функция не поддерживается

[Интерфейс...](ilibrarymanager.md)

Тип данных: VARIANT

Синтаксис Automation:

| ActiveFolderComment = iObject.ActiveFolderComment | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.ActiveFolderComment = ActiveFolderComment | Установить свойство ([* ](1.md)) |
| ActiveFolderComment = iObject.GetActiveFolderComment() | Получить свойство ([**](2.md)) |
| iObject.SetActiveFolderComment (ActiveFolderComment) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ActiveFolderComment (&ActiveFolderComment) | Получить свойство |
| --- | --- |
| iObject->put_ActiveFolderComment (ActiveFolderComment) | Установить свойство |
  
Примечание:

Комментарий текущей папки может быть многострочным. Поэтому свойство возвращает или принимает переменную типа VARIANT на безопасный массив строк SAFEARRAY (VT_ARRAY | VT_BSTR).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |