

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с атрибутами ](ck1761772.md) > [Интерфейс работы с атрибутами (ksAttributeObject) ](ksattributeobject.md) > [ksAttributeObject - методы ](ksattributeobject_methods.md) ksCreateAttr3D - Cоздать атрибут по номеру типа атрибута из библиотеки | Scroll [ [ [ ](ksattributeobject_kscreateattr3dex.md "К следующему разделу")](ksattributeobject_methods.md "На уровень выше")](ksattributeobject_kscreateattr.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksattributeobject.md)

Аналог данного метода при использовании API экспортных функций - [ksCreateAttr3D](kscreateattr3d.md).

Синтаксис Automation:

ksAttribute3D* ksCreateAttr3D (LPDISPATCH pObj,

LPDISPATCH attr,

double attrID,

BSTR libname);

Входные параметры:

| [pObj](pobj.md) | \- указатель на объект для которого создается атрибут, |
| --- | --- |
| attr | \- указатель на интерфейс параметров атрибута [ksAttributeParam](ksattributeparam.md), |
| attrID | \- уникальный номер типа атрибута, |
| libname | \- имя библиотеки атрибутов если libname = NULL- тип атрибута берется в документе. |
  
Возвращаемое значение:

| Указатель на интерфейс атрибута [ksAttribute3D](ksattribute3d.md) | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Атрибут можно добавить ко всем объектам дерева построений, кроме компонентов, сопряжений, группы сопряжений.

2\. Параметры атрибута должны быть заданы с помощью метода [KompasObject::GetParamStruct](kompasobject_getparamstruct.md) с параметром ko_Attribute с последующим наполнением массива с помощью свойств и методов интерфейса [ksAttributeParam](ksattributeparam.md).

3\. Уникальный номер типа атрибута attrID может быть получен от интерфейса [ksLibraryAttrTypeParam](kslibraryattrtypeparam.md) с помощью свойства [ksLibraryAttrTypeParam::typeid](kslibraryattrtypeparam_typeid.md). Тип атрибута должен быть предварительно создан, например, с помощью метода [ksAttributeObject::ksCreateAttrType](ksattributeobject_kscreateattrtype.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |