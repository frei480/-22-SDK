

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IUnitNumbers ](iunitnumbers.md) > [IUnitNumbers - свойства ](iunitnumbers_props.md) UnitNumber - Номер узла, заданный по индексу, или ссылке | Scroll [ [ [ ](iunitnumbers_methods.md "К следующему разделу")](iunitnumbers_props.md "На уровень выше")](iunitnumbers_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iunitnumbers.md)

Тип данных: указатель на интерфейс марки [IUnitNumber](iunitnumber.md)

Синтаксис Automation:

| UnitNumber = iObject.UnitNumber( index ) | Получить свойство([* ](1.md)) |
| --- | --- |
| UnitNumber = iObject.GetUnitNumber( index ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_UnitNumber( index, &UnitNumber ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index (Variant) | \- Индекс. |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. В качестве индекса могут использоваться следующие типы:

•индекс объекта в коллекции,

•ссылка на объект (reference),

•строковое значение текста сверху [IUnitNumber::TextUp](iunitnumber_textup.md).

Пример:

UnitNumber = iUnitNumbers.UnitNumber("TextUp");

Где "TextUp" - верхний текст номера узла.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |