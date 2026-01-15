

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с атрибутами ](ck1761772.md) > [Интерфейсы параметров атрибутов ](ck1769035.md) Табличный атрибут (Интерфейс ksAttributeParam) | Scroll [ [ [ ](ksattributeparam_props.md "К следующему разделу")](ck1769035.md "На уровень выше")](ksattributetypeparam_setcolumns.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс параметров атрибута.

Аналог данных параметров при использовании API экспортных функций - [ksAttribute](structksattribute.md).

Примечание:

1\. Перед использованием указатель на интерфейс должен быть определен с помощью метода [KompasObject::GetParamStruct](kompasobject_getparamstruct.md) с параметром ko_Attribute.

2\. При создании типа атрибута ключам key1 - key4 могут быть присвоены нулевые значения. Если заданы ненулевые значения ключей или одного из ключей, эти значения могут быть использованы в дальнейшем как дополнительные идентификаторы для поиска атрибута с помощью итератора по атрибутам [ksIterator::ksCreateAttrIterator](ksiterator_kscreateattriterator.md). При присвоении значений ключам рекомендуется для ключей key1, key3 присваивать код, идентифицирующий разработчика, для ключа key2 - код атрибута, для ключа key4 - системный код. Значения параметра key4 от 0 до 1000 зарезервированы за ЗАО "АСКОН".

3\. Значения ключей атрибута могут быть получены с помощью метода [ksAttributeObject::ksGetAttrKeysInfo](ksattributeobject_ksgetattrkeysinfo.md).

Смотрите также [KompasObject](kompasobject.md)

Подразделы:

[ksAttributeParam - свойства ](ksattributeparam_props.md)

[ksAttributeParam - методы ](ksattributeparam_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |