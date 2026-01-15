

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyGrid ](ipropertygrid.md) > [IPropertyGrid - свойства ](ipropertygrid_props.md) AutoSizeColumns - Авторазмер колонок | Scroll [ [ [ ](ipropertygrid_cellformat.md "К следующему разделу")](ipropertygrid_props.md "На уровень выше")](ipropertygrid_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertygrid.md)

Тип данных: BOOL

Синтаксис Automation:

| AutoSizeColumns = iObject.AutoSizeColumns | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.AutoSizeColumns = AutoSizeColumns | Установить свойство ([* ](1.md)) |
| AutoSizeColumns = iObject.GetAutoSizeColumns() | Получить свойство([**](2.md)) |
| iObject.SetAutoSizeColumns (AutoSizeColumns) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_AutoSizeColumns (&AutoSizeColumns) | Получить свойство |
| --- | --- |
| iObject->put_AutoSizeColumns (AutoSizeColumns) | Установить свойство |
  
Значение свойства:

| TRUE | \- расчет размера колонок от ширины элемента управления, |
| --- | --- |
| FALSE | \- фиксированный размер колонок. |
  
Примечание:

Ширина колонки определяется путем деления всей ширины элемента управления на количество колонок.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |