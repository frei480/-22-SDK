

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Таблица ](bb3106514.md) > [Интерфейс ITableRange ](itablerange.md) > [ITableRange - методы ](itablerange_methods.md) DivideCells - Разбить ячейки | Scroll [ [ [ ](icellformat.md "К следующему разделу")](itablerange_methods.md "На уровень выше")](itablerange_combinecells.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itablerange.md)

Синтаксис Automation:

BOOL DivideCells( long ColumnCount,

long RowCount,

BOOL PrepareCombine );

Синтаксис COM:

HRESULT DivideCells( long ColumnCount,

long RowCount,

BOOL PrepareCombine,

BOOL * PVal );

Входные параметры:

| ColumnCount | \- число столбцов, |
| --- | --- |
| RowCount | \- число строк, |
| PrepareCombine | \- объединить ячейки перед разбиением. |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Позволяет разбить ячейки таблицы.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |