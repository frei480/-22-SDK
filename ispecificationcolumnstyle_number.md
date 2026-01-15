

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationColumnStyle ](ispecificationcolumnstyle.md) > [ISpecificationColumnStyle - свойства ](ispecificationcolumnstyle_props.md) Number - Номер колонки данного типа | Scroll [ [ [ ](ispecificationcolumnstyle_stamplinkid.md "К следующему разделу")](ispecificationcolumnstyle_props.md "На уровень выше")](ispecificationcolumnstyle_name.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationcolumnstyle.md)

Тип данных: long

Синтаксис Automation:

| Number = iObject.Number | Получить свойство ([* ](1.md)) |
| --- | --- |
| Number = iObject.GetNumber() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Number (&Number) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Данное свойство определяет уникальный номер колонки для колонок с таким же типом. Иногда однородная (но не одинаковая) информация должна храниться в нескольких колонках, и по этой причине они имеют одинаковый тип [ColumnType](ispecificationcolumnstyle_columntype.md) Например, несколько колонок групповой спецификации содержат информацию о количестве, но числа в них разные, т.к. они относятся к разным исполнениям. Чтобы отличать такие колонки, вместе с типом задается еще и номер, отличающий колонку этого типа от других колонок такого же типа. Если разные колонки имеют одинаковый тип, то номера колонок этого типа должны быть разными.

2\. Используется только для колонок, полученных у стиля спецификации [ISpecificationStyle](ispecificationstyle.md).

3\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |