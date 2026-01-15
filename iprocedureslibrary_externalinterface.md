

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


| [API интерфейсов. Версия 7](applicate.md) > [Менеджер библиотек ](library_maneger.md) > [Интерфейс ILibrary ](ilibrary.md) > [ILibrary - методы ](ilibrary_methods.md) > [Интерфейс IProceduresLibrary ](iprocedureslibrary.md) > [IProceduresLibrary - свойства ](iprocedureslibrary_props.md) ExternalInterface - Получить указатель внешнего интерфейса | Scroll [ [ [ ](iprocedureslibrary_iconsfont.md "К следующему разделу")](iprocedureslibrary_props.md "На уровень выше")](iprocedureslibrary_executable.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprocedureslibrary.md)

Тип данных: Указатель на интерфейс IDispatch

Синтаксис Automation:

| ExternalInterface = Object.ExternalInterface | Получить свойство ([* ](1.md)) |
| --- | --- |
| ExternalInterface = Object.GetExternalInterface() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ExternalInterface( &ExternalInterface ) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Addref на выдаваемый интерфейс не выполняется.

3\. Внешний интерфейс можно использовать для обмена данными между двумя приложениями. Первое приложение передает интерфейс при вызове метода [ILibrary::Execute](ilibrary_execute.md).

4\. После выполнения [ILibrary::Execute](ilibrary_execute.md) свойство ExternalInterface возвращает NULL.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |