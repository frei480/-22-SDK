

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Таблица ](bb3106514.md) > [Интерфейс ITable ](itable.md) > [ITable - свойства ](itable_props.md) CellById - Значение в ячейке таблицы, заданное по идентификатору | Scroll [ [ [ ](itable_columnscount.md "К следующему разделу")](itable_props.md "На уровень выше")](itable_cell.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itable.md)

Тип данных: указатель на интерфейс [ITableCell](itablecell.md)

Синтаксис Automation:

| CellById = Object.CellById( CellID ) | Получить свойство([* ](1.md)) |
| --- | --- |
| CellById = Object.GetCellById( CellID ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_CellById( CellID, &CellById ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| CellID | \- Идентификатор ячейки. |
| --- | --- |
  
Примечание:

1\. Свойство позволяет получить интерфейс ячейки таблицы.

2\. Свойство доступно только для чтения.

3\. Идентификаторы ячеек задаются, начиная с 1.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |