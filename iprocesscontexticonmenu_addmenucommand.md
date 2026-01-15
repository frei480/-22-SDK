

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с контекстной панелью и меню ](ap2038597.md) > [Интерфейс IProcessContextIconMenu ](iprocesscontexticonmenu.md) > [IProcessContextIconMenu - методы ](iprocesscontexticonmenu_methods.md) AddMenuCommand - Добавить пункт меню | Scroll [ [ [ ](doc.md "К следующему разделу")](iprocesscontexticonmenu_methods.md "На уровень выше")](iprocesscontexticonmenu_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprocesscontexticonmenu.md)

Синтаксис Automation:

BOOL AddMenuCommand( long Id, BSTR Title, long Icon, BSTR IconFont );

Синтаксис COM:

HRESULT AddMenuCommand( long Id, BSTR Title, long Icon, BSTR IconFont, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Id | \- идентификатор команды, |
| --- | --- |
| Title | \- заголовок, |
| Icon | \- идентификатор иконки из шрифта, |
| IconFont | \- имя библиотечного шрифта или пустая строка для шрифта Компас. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |