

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с контекстной панелью и меню ](ap2038597.md) > [Интерфейс IContextPanel ](icontextpanel.md) > [IContextPanel - методы ](icontextpanel_methods.md) FillComboBoxImage - Заполнить комбобокс иконок по идентификатору группы команд в манифесте | Scroll [ [ [ ](icontextpanel_fillcomboboxstyle.md "К следующему разделу")](icontextpanel_methods.md "На уровень выше")](icontextpanel_fill.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icontextpanel.md)

Синтаксис Automation:

BOOL FillComboBoxImage( BSTR ComboBoxID, BSTR CommandsGroupID, VARIANT FilterCommands, long CurrentCommand );

Синтаксис COM:

HRESULT FillComboBoxImage( BSTR ComboBoxID, BSTR CommandsGroupID, VARIANT FilterCommands, long CurrentCommand, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| ComboBoxID | \- строковый идентификатор комбобокса, |
| --- | --- |
| CommandsGroupID | \- строковый идентификатор группы в манифесте библиотеки, |
| FilterCommands | \- фильтр команд, |
| CurrentCommand | \- текущая команда. |
  
Примечание:

Если в комбобокс требуется добавить только часть команд из группы, можно задать список SafeArray VT_ARRAY | VT_I4 команд, которые требуется добавить в список.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |