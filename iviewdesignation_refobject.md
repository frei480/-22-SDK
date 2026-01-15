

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IViewDesignation ](iviewdesignation.md) > [IViewDesignation - свойства ](iviewdesignation_props.md) RefObject - Ссылка на объект "Стрелка вида", "Линия разреза" или "Выносной элемент" | Scroll [ [ [ ](iviewdesignation_showangle.md "К следующему разделу")](iviewdesignation_props.md "На уровень выше")](iviewdesignation_drawingtext.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iviewdesignation.md)

Тип данных: VARIANT

Синтаксис Automation:

| RefObject = iObject.RefObject | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.RefObject = RefObject | Установить свойство ([* ](1.md)) |
| RefObject = iObject.GetRefObject() | Получить свойство ([**](2.md)) |
| iObject.SetRefObject (RefObject) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_RefObject (&RefObject) | Получить свойство |
| --- | --- |
| iObject->put_RefObject (RefObject) | Установить свойство |
  
Примечание:

Свойство позволяет получить или установить ссылку на объект "Стрелка вида", "Линия разреза", "Выносной элемент".

Наименование из этого объекта используется в формировании обозначения вида. Если вид ассоциативный, свойство работает как readOnly (только для чтения). В настоящее время свойство реализовано через reference на объект.

VARIANT pVal;

pVal.lVal = p; // reference объекта

pVal.vt = VT_I4; // тип long

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |