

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IMark ](imark.md) > [IMark - свойства ](imark_props.md) Name - Имя марки | Scroll [ [ [ ](imark_number.md "К следующему разделу")](imark_props.md "На уровень выше")](imark_comment.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imark.md)

Тип данных: указатель на интерфейс [IText](itext.md)

Синтаксис Automation:

| Name = iObject.Name | Получить свойство([* ](1.md)) |
| --- | --- |
| Name = iObject.GetName() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Name(&Name) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Имя марки и номер марки [IMark::Number](imark_number.md) можно использовать для поиска марки в коллекции марок [IMarks](imarks.md).

3\. Для поиска в функции [IDrawingObjects::Item](idrawingobjects_item.md) или [IMarks::Mark](imarks_mark.md) нужно передать суммарную строку, включающую в себя имя марки + номер марки без дополнительных разделителей.

Пример:

mark = iMarks.Mark("A1");

где "А" - имя марки

"1" - номер марки

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |