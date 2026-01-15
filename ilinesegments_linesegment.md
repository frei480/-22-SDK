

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс ILineSegments ](ilinesegments.md) > [ILineSegments - свойства ](ilinesegments_props.md) LineSegment - Отрезок, заданный по индексу | Scroll [ [ [ ](ilinesegments_methods.md "К следующему разделу")](ilinesegments_props.md "На уровень выше")](ilinesegments_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilinesegments.md)

Тип данных: указатель на интерфейс отрезка [ILineSegment](ilinesegment.md)

Синтаксис Automation:

| LineSegment = iObject.LineSegment( Index ); | Получить свойство([* ](1.md)) |
| --- | --- |
| LineSegment = iObject.GetLineSegment( Index ); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_LineSegment( Index, &LineSegment ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index (Variant) | \- Индекс отрезка в коллекции. Поддерживаются следующие типы: \- VT_I4 - индекс объекта, \- reference объекта. |
| --- | --- |
  
Примечание:

Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |