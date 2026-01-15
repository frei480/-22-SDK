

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


| [API интерфейсов. Версия 7](applicate.md) > [Печать ](bh1473974.md) > [Интерфейс IPrintJob ](iprintjob.md) > [IPrintJob - свойства ](iprintjob_props.md) PagePrintableFlag - Признак печатаемости страницы по ее индексам | Scroll [ [ [ ](iprintjob_sheetscount.md "К следующему разделу")](iprintjob_props.md "На уровень выше")](iprintjob_pagescount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprintjob.md)

Тип данных: BOOL

Синтаксис Automation:

| PagePrintableFlag = Object.PagePrintableFlag( WPage, HPage ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.PagePrintableFlag( WPage, HPage ) = PagePrintableFlag | Установить свойство ([* ](1.md)) |
| PagePrintableFlag = Object.GetPagePrintableFlag( WPage, HPage ) | Получить свойство ([**](2.md)) |
| Object.SetPagePrintableFlag( WPage, HPage, DimensionLineScale ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_PagePrintableFlag( WPage, HPage, &PagePrintableFlag ) | Получить свойство |
| --- | --- |
| Object.put_PagePrintableFlag( WPage, HPage, PagePrintableFlag ) | Установить свойство |
  
Входные параметры:

| long WPage | \- индекс страницы по горизонтали, |
| --- | --- |
| long HPage | \- индекс страницы по вертикали. |
  
Примечание:

1\. Свойство позволяет включить/отключить печать страницы по ее индексам (по горизонтали и вертикали). Если индексы заданы вне диапазона, возвращается FALSE.

2\. Состояние страницы сбросится, если в результате перемещения листов какой-либо из ее индексов станет не действительным.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |