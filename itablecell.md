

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Таблица ](bb3106514.md) Интерфейс ITableCell | Scroll [ [ [ ](itablecell_props.md "К следующему разделу")](bb3106514.md "На уровень выше")](icellboundaries_linevisible.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс для работы c таблицами.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[ITableCell](itablecell.md)

[ICellFormat](icellformat.md)

[ICellBoundaries](icellboundaries.md)

Описание:

1\. Интерфейс можно получить с помощью метода интерфейса сетки таблицы [ITable::Cell](itable_cell.md) или свойства [ITable::CellById](itable_cellbyid.md).

2\. Для ячейки таблицы 2D документа посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md) интерфейс позволяет получить следующие дополнительные интерфейсы:

•[ICellFormat](icellformat.md) \- формат ячейки,

•[ICellBoundaries](icellboundaries.md) \- границы ячейки.

3\. Для ячейки таблицы допуска формы интерфейсы ICellFormat и ICellBoundaries не поддерживаются.

Подразделы:

[ITableCell - свойства ](itablecell_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |