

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) Интерфейс ISpecificationColumnItems | Scroll [ [ [ ](ispecificationcolumnitems_props.md "К следующему разделу")](spec_work.md "На уровень выше")](ispecificationbaseobjects_getspecificationobjectsforgeom.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс коллекции элементов колонки объекта спецификации.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IKompasCollection](ikompascollection.md)

[ISpecificationColumnItems](ispecificationcolumnitems.md)

Описание:

Количество элементов колонки зависит от типа колонки.

Колонки типа Целое, Вещественное или Строка имеют только один элемент соответствующего типа.

Колонка типа запись (ksValueTypeRecord см. [ISpecificationColumn::ValueType](ispecificationcolumn_valuetype.md)) может иметь более одного элемента.

Если базовый объект спецификации создан на основе атрибута, то количество элементов в колонке будет равно количеству колонок атрибута. Если объекту не указан тип атрибута, то в колонке типа запись будет один элемент с типом значения - строка.

Примечание:

1\. Управляет массивом интерфейсов [ISpecificationColumnItem](ispecificationcolumnitem.md).

2\. Данный интерфейс можно получить от интерфейса колонки объекта спецификации [ISpecificationColumn](ispecificationcolumn.md) с помощью свойства [ISpecificationColumn::ColumnItems](ispecificationcolumn_columnitems.md).

Подразделы:

[ISpecificationColumnItems - свойства ](ispecificationcolumnitems_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |