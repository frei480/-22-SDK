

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IViewDesignation ](iviewdesignation.md) > [IViewDesignation - свойства ](iviewdesignation_props.md) ShowName - Показывать наименование | Scroll [ [ [ ](iviewdesignation_showpage.md "К следующему разделу")](iviewdesignation_props.md "На уровень выше")](iviewdesignation_showangle.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iviewdesignation.md)

Тип данных: BOOL

Синтаксис Automation:

| ShowName = iObject.ShowName | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.ShowName = ShowName | Установить свойство ([* ](1.md)) |
| ShowName = iObject.GetShowName() | Получить свойство ([**](2.md)) |
| iObject.SetShowName (ShowName) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ShowName(&ShowName) | Получить свойство |
| --- | --- |
| iObject->put_ShowName(ShowName) | Установить свойство |
  
Примечание:

Если свойство возвращает TRUE, в обозначении вида включается наименование из ссылки на объект например (A-A).

Если FALSE, наименование из обозначения выключается.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |