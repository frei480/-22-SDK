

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationBaseObject ](ispecificationbaseobject.md) > [ISpecificationBaseObject - свойства ](ispecificationbaseobject_props.md) AttributeNumber - Номер типа атрибута | Scroll [ [ [ ](ispecificationbaseobject_commentobjects.md "К следующему разделу")](ispecificationbaseobject_props.md "На уровень выше")](ispecificationbaseobject_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationbaseobject.md)

Тип данных: double

Синтаксис Automation:

| AttributeNumber = iObject.AttributeNumber | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.AttributeNumber = AttributeNumber | Установить свойство ([* ](1.md)) |
| AttributeNumber = iObject.GetAttributeNumber() | Получить свойство ([**](2.md)) |
| iObject.SetAttributeNumber( AttributeNumber ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_AttributeNumber( &AttributeNumber ) | Получить свойство |
| --- | --- |
| iObject->put_AttributeNumber( AttributeNumber ) | Установить свойство |
  
Примечание:

Позволяет получить используемый тип атрибута для колонки с типом значения ksValueTypeRecord [ISpecificationColumn::ValueType](ispecificationcolumn_valuetype.md), и установить новый. Если требуется просто удалить тип атрибута, то в качестве значения этого свойства надо присвоить 0. В этом случае значение колонки с типом ksValueTypeRecord будет аналогично типу ksValueTypeString. Изменение этого свойства вступит в силу после вызова метода [ISpecificationObject::Update](ispecificationobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |