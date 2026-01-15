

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


| [API интерфейсов. Версия 7](applicate.md) > [Менеджер библиотек ](library_maneger.md) > [Интерфейс ILibrary ](ilibrary.md) > [ILibrary - свойства ](ilibrary_props.md) LibraryManagerFolder - Папка библиотеки в Менеджере библиотек | Scroll [ [ [ ](ilibrary_librarytype.md "К следующему разделу")](ilibrary_props.md "На уровень выше")](ilibrary_enable.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilibrary.md)

Тип данных: BSTR (строка)

Синтаксис Automation:

| LibraryManagerFolder = iObject.LibraryManagerFolder | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject->get_LibraryManagerFolder( &LibraryManagerFolder ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_LibraryManagerFolder( &LibraryManagerFolder ) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Если библиотека зарегистрирована в Менеджере библиотек, то свойство позволяет получить в виде строки папку или папки, где библиотека располагается. Если папка является вложенной в другую папку, имена папок отделяются символом "|".

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |