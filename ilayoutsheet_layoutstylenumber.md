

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Листы и оформление ](bb2345331.md) > [Интерфейс ILayoutSheet ](ilayoutsheet.md) > [ILayoutSheet - свойства ](ilayoutsheet_props.md) LayoutStyleNumber - Номер стиля оформления | Scroll [ [ [ ](ilayoutsheet_sheettype.md "К следующему разделу")](ilayoutsheet_props.md "На уровень выше")](ilayoutsheet_layoutlibraryfilename.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilayoutsheet.md)

Тип данных: double

Синтаксис Automation:

| LayoutStyleNumber = iObject.LayoutStyleNumber | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.LayoutStyleNumber = LayoutStyleNumber | Установить свойство ([* ](1.md)) |
| LayoutStyleNumber = iObject.GetLayoutStyleNumber() | Получить свойство ([**](2.md)) |
| iObject.SetLayoutStyleNumber (LayoutStyleNumber) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_LayoutStyleNumber (&LayoutStyleNumber) | Получить свойство |
| --- | --- |
| iObject->put_LayoutStyleNumber (LayoutStyleNumber) | Установить свойство |
  
Примечание:

Данное свойство позволяет получить\изменить номер используемого стиля в библиотеке стилей оформлений (см. [LayoutLibraryFileName](ilayoutsheet_layoutlibraryfilename.md)). После изменения значений свойств формата листа оформления, для того чтобы изменения вступили в силу, надо вызвать метод [Update](ilayoutsheet_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |