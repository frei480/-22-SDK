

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) > [Коллекции обозначений ](bb3219842.md) > [Интерфейс IDrawingTables ](idrawingtables.md) > [IDrawingTables - методы ](idrawingtables_methods.md) Add - Создать новый элемент и добавить его в коллекцию | Scroll [ [ [ ](idrawingtables_load.md "К следующему разделу")](idrawingtables_methods.md "На уровень выше")](idrawingtables_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idrawingtables.md)

Синтаксис Automation:

LPDISPATCH Add( long RowsCount,

long ColumnsCount,

double RowHeigh,

double ColumnsWidth,

long titlePos);

Синтаксис COM:

HRESULT Add( long RowsCount,

long ColumnsCount,

double RowHeigh,

double ColumnsWidth,

ksTableTileLayoutEnum titlePos,

IDrawingTable ** Result);

Входные параметры:

| RowsCount | \- количество строк таблицы, |
| --- | --- |
| ColumnsCount | \- количество столбцов таблицы, |
| RowHeigh | \- высота строк, |
| ColumnsWidth | \- ширина столбцов, |
| titlePos | \- расположение заголовка таблицы. |
  
Возвращаемое значение:

|  | \- Указатель на интерфейс таблицы на чертеже [IDrawingTable](idrawingtable.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |