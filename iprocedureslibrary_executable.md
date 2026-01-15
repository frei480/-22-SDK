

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


| [API интерфейсов. Версия 7](applicate.md) > [Менеджер библиотек ](library_maneger.md) > [Интерфейс ILibrary ](ilibrary.md) > [ILibrary - методы ](ilibrary_methods.md) > [Интерфейс IProceduresLibrary ](iprocedureslibrary.md) > [IProceduresLibrary - свойства ](iprocedureslibrary_props.md) Executable - Признак выполнения библиотеки | Scroll [ [ [ ](iprocedureslibrary_externalinterface.md "К следующему разделу")](iprocedureslibrary_props.md "На уровень выше")](iprocedureslibrary_currentcommand.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprocedureslibrary.md)

Тип данных: BOOL

Синтаксис Automation:

| Executable = iObject.Executable | Получить свойство ([* ](1.md)) |
| --- | --- |
| Executable = iObject.GetExecutable() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Executable( &Executable ) | Получить свойство |
| --- | --- |
  
Примечание:

Если выполняется команда библиотеки или отрабатывается событие, на которое подписалась библиотека, то свойство вернет TRUE.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |