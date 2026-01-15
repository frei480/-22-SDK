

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Листовое тело ](bc2753655.md) > [Интерфейс ISheetMetalContainer ](isheetmetalcontainer.md) > [ISheetMetalContainer - свойства ](isheetmetalcontainer_props.md) > [Интерфейс ISheetMetalLineBend ](isheetmetallinebend.md) > [ISheetMetalLineBend - свойства ](isheetmetallinebend_props.md) Line - Прямолинейный объект (отрезок эскиза или ломаной, ребро или ось) | Scroll [ [ [ ](isheetmetallinebend_radius.md "К следующему разделу")](isheetmetallinebend_props.md "На уровень выше")](isheetmetallinebend_internalradius.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isheetmetallinebend.md)

Тип данных: указатель на интерфейс объекта [IModelObject](imodelobject.md)

Синтаксис Automation:

| Line = iObject.Line; | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Line = Line; | Установить свойство ([* ](1.md)) |
| Line = iObject.GetLine; | Получить свойство ([**](2.md)) |
| iObject.SetLine( Line ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Line( &Line ); | Получить свойство |
| --- | --- |
| iObject->put_Line( Line ); | Установить свойство |
  
Примечание.

Позволяет получать и устанавливать прямолинейный объект (отрезок эскиза или ломанной, ребро или ось), относительно которого сгибается листовое тело. Прямолинейный объект и грань (массив граней), участвующие в операции "сгиб по линии", должны располагаться в одной плоскости.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |