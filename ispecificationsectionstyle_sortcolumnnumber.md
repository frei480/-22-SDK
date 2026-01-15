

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationSectionStyle ](ispecificationsectionstyle.md) > [ISpecificationSectionStyle - свойства ](ispecificationsectionstyle_props.md) SortColumnNumber - Номер колонки, в которой необходимо проводить сортировку | Scroll [ [ [ ](ispecificationsectionstyle_sortcolumnnumberex.md "К следующему разделу")](ispecificationsectionstyle_props.md "На уровень выше")](ispecificationsectionstyle_number.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationsectionstyle.md)

Тип данных: long

Синтаксис Automation:

| SortColumnNumber = iObject.SortColumnNumber | Получить свойство ([* ](1.md)) |
| --- | --- |
| SortColumnNumber = iObject.GetSortColumnNumber() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_SortColumnNumber (&SortColumnNumber) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Данное свойство определяет уникальный номер колонки для колонок с типом [SortColumnType](ispecificationsectionstyle_sortcolumntype.md), по которой будет производится сортировка объектов в разделе. Иногда однородная (но не одинаковая) информация должна храниться в нескольких колонках и по этой причине они имеют одинаковый тип [ColumnType](ispecificationcolumnstyle_columntype.md).

Чтобы отличать такие колонки, вместе с типом задается еще и номер, отличающий колонку этого типа от других колонок такого же типа.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |