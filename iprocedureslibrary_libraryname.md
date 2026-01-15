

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


| [API интерфейсов. Версия 7](applicate.md) > [Менеджер библиотек ](library_maneger.md) > [Интерфейс ILibrary ](ilibrary.md) > [ILibrary - методы ](ilibrary_methods.md) > [Интерфейс IProceduresLibrary ](iprocedureslibrary.md) > [IProceduresLibrary - свойства ](iprocedureslibrary_props.md) LibraryName - Имя библиотеки, возвращаемое функцией LIBRARYNAME или LIBRARYID | Scroll [ [ [ ](iprocedureslibrary_procedures.md "К следующему разделу")](iprocedureslibrary_props.md "На уровень выше")](iprocedureslibrary_iconsfont.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprocedureslibrary.md)

Тип данных: BSTR

Синтаксис Automation:

| LibraryName = Object.LibraryName | Получить свойство ([* ](1.md)) |
| --- | --- |
| LibraryName = Object.GetLibraryName() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_LibraryName( &LibraryName ) | Получить свойство |
| --- | --- |
  
Примечание:

Свойство возвращает имя библиотеки, возвращаемое функцией [LIBRARYNAME](libraryname.md) или [LIBRARYID](libraryid.md).

Отображаемое имя библиотеки может отличаться, если в библиотеке реализована функция [DisplayLibraryName](displaylibraryname.md).

Для получения отображаемого имени библиотеки используется свойство [ILibrary::Name](ilibrary_name.md).

При получении библиотеки по имени из коллекции можно использовать как отображаемое, так и внутреннее имя.

Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |