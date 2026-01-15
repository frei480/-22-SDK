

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Параметры сохранения растра (Интерфейсы ksRasterFormatParam, IRasterFormatParam) ](ksrasterformatparam.md) > [IRasterFormatParam - свойства ](ksrasterformatparam_props.md) pages - Список диапазонов выводимых страниц | Scroll [ [ [ ](ksrasterformatparam_rangeindex.md "К следующему разделу")](ksrasterformatparam_props.md "На уровень выше")](ksrasterformatparam_onlythinline.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksrasterformatparam.md)

Тип данных: строка

Значения свойства:

Формат списка - "beg1-end1, beg2-end2, beg3-end3, ...",

где begN - начало N-го интервала, endN - конец N-го интервала.

Например, "1-18, 24-25".

Синтаксис Automation:

| pages = iRasterFormatParam.pages | Получить свойство([* ](1.md)) |
| --- | --- |
| iRasterFormatParam.pages = pages | Установить свойство ([* ](1.md)) |
| pages = iRasterFormatParam.GetPages() | Получить свойство ([**](2.md)) |
| iRasterFormatParam.SetPages(pages) | Установить свойство ([**](2.md)) |
  
Примечание:

1\. Свойство используется для многолистовых документов (текстовых документов и спецификаций).

2\. Если строка пуста, свойство не используется.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |