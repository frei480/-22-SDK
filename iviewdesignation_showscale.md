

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IViewDesignation ](iviewdesignation.md) > [IViewDesignation - свойства ](iviewdesignation_props.md) ShowScale - Показывать масштаб | Scroll [ [ [ ](iviewdesignation_showturn.md "К следующему разделу")](iviewdesignation_props.md "На уровень выше")](iviewdesignation_showpage.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iviewdesignation.md)

Тип данных: BOOL

Синтаксис Automation:

| ShowScale = iObject.ShowScale | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.ShowScale = ShowScale | Установить свойство ([* ](1.md)) |
| ShowScale = iObject.GetShowScale() | Получить свойство ([**](2.md)) |
| iObject.SetShowScale (ShowScale) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ShowScale( &ShowScale ) | Получить свойство |
| --- | --- |
| iObject->put_ShowScale( ShowScale ) | Установить свойство |
  
Примечание:

Если свойство возвращает TRUE, в обозначении вида включается масштаб.

Если FALSE, масштаб из обозначения выключается.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |