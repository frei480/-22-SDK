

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyGrid ](ipropertygrid.md) > [IPropertyGrid - свойства ](ipropertygrid_props.md) CellFormat - Формат вывода текста в ячейке | Scroll [ [ [ ](ipropertygrid_celltext.md "К следующему разделу")](ipropertygrid_props.md "На уровень выше")](ipropertygrid_autosizecolumns.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertygrid.md)

Тип данных: long

Синтаксис Automation:

| CellFormat = iObject.CellFormat (nRow, nCol) | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.CellFormat (nRow, nCol) = CellFormat | Установить свойство ([* ](1.md)) |
| CellFormat = iObject.GetCellFormat (nRow, nCol) | Получить свойство([**](2.md)) |
| iObject.SetCellFormat (nRow, nCol, CellFormat) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_CellFormat (nRow, nCol, &CellFormat) | Получить свойство |
| --- | --- |
| iObject->put_CellFormat (nRow, nCol, CellFormat) | Установить свойство |
  
Входные параметры:

| nRow (long) | \- индекс строки, |
| --- | --- |
| nCol (long) | \- индекс колонки. |
  
Значение свойства:

| формат вывода текста в ячейке. |  |
| --- | --- |
  
Примечание:

Формат вывода текста в ячейке задается стандартными значениями, используемыми в методе DrawText ОС Windows.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |