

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationColumn ](ispecificationcolumn.md) > [ISpecificationColumn - свойства ](ispecificationcolumn_props.md) ValueType - Тип значения колонки | Scroll [ [ [ ](ispecificationcolumnitem.md "К следующему разделу")](ispecificationcolumn_props.md "На уровень выше")](ispecificationcolumn_text.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationcolumn.md)

Тип данных: из перечисления [ksValueTypeEnum](ksvaluetypeenum.md)

Синтаксис Automation:

| ValueType = iObject.ValueType | Получить свойство ([* ](1.md)) |
| --- | --- |
| ValueType = iObject.GetValueType() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ValueType( &ValueType ) | Получить свойство |
| --- | --- |
  
Значение свойства:

| ksValueTypeInteger | \- Колонка содержит целое со знаком и состоит из одного элемента, |
| --- | --- |
| ksValueTypeFloat | \- Колонка содержит вещественное число и состоит из одного элемента, |
| ksValueTypeString | \- Колонка содержит строку длиной 255 символов и состоит из одного элемента, |
| ksValueTypeRecord | \- Колонка содержит запись, количество элементов в колонке определяется типом атрибута. |
  
Примечание:

1\. Тип ksValueTypeRecord доступен только для базовых объектов спецификации, и может быть только одна колонка данного типа. Тип атрибута для такой колонки определяется при создании базового объекта (см. AttributeNumber, [ISpecificationBaseObject::AttributeNumber](ispecificationbaseobject_attributenumber.md) и [ISpecificationBaseObjects::Add](ispecificationbaseobjects_add.md)). Если тип атрибута 0 или объект не является базовым объектом спецификации, то данная колонка используется аналогично колонкам с типом значения ksValueTypeString.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |