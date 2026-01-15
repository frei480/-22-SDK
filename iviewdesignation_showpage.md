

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IViewDesignation ](iviewdesignation.md) > [IViewDesignation - свойства ](iviewdesignation_props.md) ShowPage - Показывать лист | Scroll [ [ [ ](iviewdesignation_showscale.md "К следующему разделу")](iviewdesignation_props.md "На уровень выше")](iviewdesignation_showname.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iviewdesignation.md)

Тип данных: BOOL

Синтаксис Automation:

| ShowPage = iObject.ShowPage | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.ShowPage = ShowPage | Установить свойство ([* ](1.md)) |
| ShowPage = iObject.GetShowPage() | Получить свойство ([**](2.md)) |
| iObject.SetShowPage (ShowPage) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ShowPage (&ShowPage) | Получить свойство |
| --- | --- |
| iObject->put_ShowPage (ShowPage) | Установить свойство |
  
Примечание:

Если свойство возвращает TRUE, в обозначении вида включается номер листа.

Если FALSE, номер листа из обозначения выключается.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |