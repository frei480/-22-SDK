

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationColumnItem ](ispecificationcolumnitem.md) > [ISpecificationColumnItem - свойства ](ispecificationcolumnitem_props.md) ValueType - Тип значения элемента колонки | Scroll [ [ [ ](ispecificationcolumnitem_visible.md "К следующему разделу")](ispecificationcolumnitem_props.md "На уровень выше")](ispecificationcolumnitem_value.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationcolumnitem.md)

Тип данных: из перечисления [ksValueTypeEnum](ksvaluetypeenum.md)

Синтаксис Automation:

| ValueType = iObject.ValueType | Получить свойство ([* ](1.md)) |
| --- | --- |
| ValueType = iObject.GetValueType() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ValueType( &ValueType ) | Получить свойство |
| --- | --- |
  
Значение свойства:

| ksValueTypeInteger | \- Элемент колонки содержит целое со знаком и состоит из одного элемента, |
| --- | --- |
| ksValueTypeFloat | \- Элемент колонки – вещественное число и состоит из одного элемента, |
| ksValueTypeString | \- Элемент колонки – строка длиной 255 символов и состоит из одного элемента, |
| ksValueTypeRecord | \- не используется. |
  
Примечание:

1\. См также [ISpecificationColumnItem::Value](ispecificationcolumnitem_value.md).

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |