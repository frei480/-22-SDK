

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с атрибутами ](ck1761772.md) > [Интерфейс работы с атрибутами (ksAttributeObject) ](ksattributeobject.md) > [ksAttributeObject - методы ](ksattributeobject_methods.md) ksSetAttrType - Изменить тип атрибута в библиотеке или текущем документе | Scroll [ [ [ ](ksattributeobject_kssetattrvalue.md "К следующему разделу")](ksattributeobject_methods.md "На уровень выше")](ksattributeobject_kssetattrrow.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksattributeobject.md)

Аналог данного метода при использовании API экспортных функций - [ksSetAttrType](kssetattrtype.md).

Синтаксис Automation:

double ksSetAttrType (double attrID,

BSTR libName,

LPDISPATCH attrType,

BSTR password);

Входные параметры:

| attrID | \- уникальный номер типа атрибута, |
| --- | --- |
| libName | \- имя библиотеки типов атрибутов, если libname = NULL, то тип атрибута изменяется в текущем документе, |
| attrType | \- указатель на интерфейс параметров типа табличного атрибута [ksAttributeTypeParam](ksattributetypeparam.md), |
| password | \- пароль типа атрибута. |
  
Возвращаемое значение:

| уникальный номер типа атрибута | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Уникальный номер типа атрибута attrID может быть получен от интерфейса [ksLibraryAttrTypeParam](kslibraryattrtypeparam.md) с помощью свойства [ksLibraryAttrTypeParam::typeid](kslibraryattrtypeparam_typeid.md) или с помощью метода [ksAttributeObject::ksGetAttrKeysInfo](ksattributeobject_ksgetattrkeysinfo.md). Тип атрибута типа должен быть предварительно создан, например, с помощью метода [ksAttributeObject::ksCreateAttrType](ksattributeobject_kscreateattrtype.md).

2\. Перед использованием указатель attrType должен быть получен с помощью метода [KompasObject::GetParamStruct](kompasobject_getparamstruct.md) с параметром ko_AttributeType с последующим наполнением параметрами с помощью свойств и методов интерфейса [ksAttributeTypeParam](ksattributetypeparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |