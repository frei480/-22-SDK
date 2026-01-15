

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyGrid ](ipropertygrid.md) > [IPropertyGrid - свойства ](ipropertygrid_props.md) CellText - Текст в ячейке | Scroll [ [ [ ](ipropertygrid_columncount.md "К следующему разделу")](ipropertygrid_props.md "На уровень выше")](ipropertygrid_cellformat.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertygrid.md)

Тип данных: строка

Синтаксис Automation:

| cllText = iObject.CellText (nRow, nCol) | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.CellText (nRow, nCol ) = CellText | Установить свойство ([* ](1.md)) |
| CellText = iObject.GetCellText (nRow, nCol) | Получить свойство([**](2.md)) |
| iObject.SetCellText (nRow, nCol, CellText) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_CellText (nRow, nCol, &CellText) | Получить свойство |
| --- | --- |
| iObject->put_CellText (nRow, nCol, CellText) | Установить свойство |
  
Входные параметры:

| nRow (long) | \- индекс строки, |
| --- | --- |
| nCol (long) | \- индекс колонки. |
  
Значение свойства:

| Текст в ячейке. |  |
| --- | --- |
  
Примечание:

Позволяет получить/установить текст в ячейке.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |