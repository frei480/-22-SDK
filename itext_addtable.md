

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Текст ](bb2377713.md) > [Интерфейс IText ](itext.md) > [IText - методы ](itext_methods.md) AddTable - Добавить таблицу в текст (для текстового документа) | Scroll [ [ [ ](itext_addtextline.md "К следующему разделу")](itext_methods.md "На уровень выше")](itext_addbefore.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itext.md)

Синтаксис Automation:

LPDISPATCH AddTable( long IndexAt,

long RowsCount,

long ColumnsCount,

double RowHeigh,

double ColumnsWidth,

ksTableTileLayoutEnum TitlePos );

Синтаксис COM:

HRESULT AddTable( long IndexAt,

long RowsCount,

long ColumnsCount,

double RowHeigh,

double ColumnsWidth,

ksTableTileLayoutEnum TitlePos,

ITextTable ** Result );

Возвращаемое значение:

Указатель на интерфейс таблицы [ITextTable](itexttable.md)

Входные параметры:

| RowsCount | \- количество строк, |
| --- | --- |
| ColumnsCount | \- количество столбцов, |
| RowHeigh | \- высота строк, |
| ColumnsWidth | \- ширина столбцов, |
| TitlePos | \- расположение заголовка таблицы (из перечисления [ksTableTileLayoutEnum)](kstabletilelayoutenum.md). |
  
Выходные параметры:

| IndexAt | \- индекс строки текста, с которой вставляется таблица. |
| --- | --- |
  
Метод позволяет вставить таблицу в текстовый документ

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |