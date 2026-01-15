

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Таблицы отчетов ](ba1858294.md) > [Интерфейс IReportStyle ](ireportstyle.md) > [IReportStyle - методы ](ireportstyle_methods.md) GetSortParameters - Параметры сортировки | Scroll [ [ [ ](ireportstyle_init.md "К следующему разделу")](ireportstyle_methods.md "На уровень выше")](ireportstyle_deletecolumn.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ireportstyle.md)

Синтаксис Automation:

BOOL GetSortParameters( long Level, long * ColumnNumber, ksSortTypeEnum * SortType );

Синтаксис COM:

HRESULT GetSortParameters( long Level, long * ColumnNumber, ksSortTypeEnum * SortType, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Level | \- уровень сортировки. |
| --- | --- |
  
Выходные параметры:

| ColumnNumber | \- номер колонки, |
| --- | --- |
| SortType | \- тип сортировки. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |