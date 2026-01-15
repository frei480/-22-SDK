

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IUnitNumber ](iunitnumber.md) > [IUnitNumber - свойства ](iunitnumber_props.md) TextUp - Текст сверху | Scroll [ [ [ ](iunitnumber_x.md "К следующему разделу")](iunitnumber_props.md "На уровень выше")](iunitnumber_textdown.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iunitnumber.md)

Тип данных: указатель на интерфейс текста [IText](itext.md)

Синтаксис Automation:

| TextUp = iObject.TextUp | Получить свойство([* ](1.md)) |
| --- | --- |
| TextUp = iObject.TextUp() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_TextUp( &TextUp) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Текст можно использовать для поиска номера узла в коллекции [IUnitNumbers](iunitnumbers.md). Для поиска в функции [IDrawingObjects::Item](idrawingobjects_item.md) или [IUnitNumbers::UnitNumber](iunitnumbers_unitnumber.md) нужно передать строковое значение текста.

Пример:

UnitNumber = iUnitNumbers.UnitNumber("TextUp"),

где "TextUp" - текст сверху номера узла.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |