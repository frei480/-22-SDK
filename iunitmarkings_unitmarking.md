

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IUnitMarkings ](iunitmarkings.md) > [IUnitMarkings - свойства ](iunitmarkings_props.md) UnitMarking - Обозначение узла, заданное по индексу, ссылке или тексту | Scroll [ [ [ ](iunitmarkings_methods.md "К следующему разделу")](iunitmarkings_props.md "На уровень выше")](iunitmarkings_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iunitmarkings.md)

Тип данных: указатель на интерфейс [IUnitMarking](iunitmarking.md)

Синтаксис Automation:

| UnitMarking = iObject.UnitMarking(index) | Получить свойство([* ](1.md)) |
| --- | --- |
| UnitMarking = iObject.GetUnitMarking(index) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_UnitMarking(index, &UnitMarking) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index (Variant) | \- Индекс обозначения узла в коллекции. Поддерживаются следующие типы: \- VT_I4 - индекс объекта, \- reference объекта \- строковое значение текста сверху [IUnitMarking::TextUp](iunitmarking_textup.md). |
| --- | --- |
  
Пример:

UnitMarking = iUnitMarkings.UnitMarking("A1");

где "А1" - текст сверху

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