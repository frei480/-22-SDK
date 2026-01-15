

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Листы и оформление ](bb2345331.md) > [Интерфейс ILayoutSheet ](ilayoutsheet.md) > [ILayoutSheet - свойства ](ilayoutsheet_props.md) Format - Формат листа | Scroll [ [ [ ](ilayoutsheet_layoutlibraryfilename.md "К следующему разделу")](ilayoutsheet_props.md "На уровень выше")](ilayoutsheet_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilayoutsheet.md)

Тип данных: указатель на интерфейс [ISheetFormat](isheetformat.md) формата листа оформления

Синтаксис Automation:

| Format = iObject.Format | Получить свойство([* ](1.md)) |
| --- | --- |
| Format = iObject.GetFormat() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Format (&Format) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Данное свойство определяет формат листа оформления. После изменения значений свойств формата листа оформления, для того чтобы изменения вступили в силу, надо вызвать метод [Update](ilayoutsheet_update.md).

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |