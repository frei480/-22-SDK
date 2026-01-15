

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Тексты ](bc3335025.md) > [Интерфейс IModelTables ](imodeltables.md) > [IModelTables - методы ](imodeltables_methods.md) Add - Добавить таблицу в коллекцию | Scroll [ [ [ ](imodeltables_load.md "К следующему разделу")](imodeltables_methods.md "На уровень выше")](imodeltables_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imodeltables.md)

Синтаксис Automation:

LPDISPATCH Add( long RowsCount, long ColumnsCount, double RowHeigh, double ColumnsWidth, ksTableTileLayoutEnum TitlePos );

Синтаксис COM:

HRESULT Add( long RowsCount, long ColumnsCount, double RowHeigh, double ColumnsWidth, ksTableTileLayoutEnum TitlePos, IModelTable * * Result );

Возвращаемое значение:

|  | Указатель на интерфейс [IModelTable](imodeltable.md). |
| --- | --- |
  
Входные параметры:

| RowsCount | \- количество строк, |
| --- | --- |
| ColumnsCount | \- количество колонок, |
| RowHeigh | \- высота ячеек, |
| ColumnsWidth | \- ширина ячеек, |
| TitlePos | \- положение заголовка таблицы из перечисления [ksTableTileLayoutEnum](kstabletilelayoutenum.md). |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |