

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


| [API интерфейсов. Версия 5](ag57940.md) > [Интерфейсы работы с атрибутами ](ck1761772.md) > [Интерфейс работы с атрибутами (ksAttributeObject) ](ksattributeobject.md) > [ksAttributeObject - методы ](ksattributeobject_methods.md) ksCreateAttr3DEx - Cоздать атрибут по номеру типа атрибута из библиотеки libname | Scroll [ [ [ ](ksattributeobject_kscreateattrtype.md "К следующему разделу")](ksattributeobject_methods.md "На уровень выше")](ksattributeobject_kscreateattr3d.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksattributeobject.md)

Аналог данного метода при использовании API экспортных функций - [ksCreateAttr3DEx](kscreateattr3dex.md).

Синтаксис Automation:

ksAttribute3D * ksCreateAttr3DEx (LPDISPATCH pObj,

LPDISPATCH pSourcePart,

LPDISPATCH attr,

double attrID,

BSTR libname);

Входные параметры:

| [pObj](pobj.md) | \- указатель на объект для которого создается атрибут, |
| --- | --- |
| sourcePart | \- указатель на интерфейс вставки детали [IPart,](kspart.md) |
| attr | \- указатель на структуру параметров атрибута [ksAttribute](structksattribute.md), |
| attrID | \- уникальный номер типа атрибута, |
| libName | \- имя библиотеки типов атрибутов, если libname = NULL, то тип атрибута берется в документе. |
  
Возвращаемое значение:

| Указатель на атрибут [IAttribute3D](ksattribute3d.md) | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Если libname = NULL - тип атрибута берется в документе.

2\. pObj - может быть равен:

•NULL или указателю на интерфейс 3d документа [IDocument3D](ksdocument3d.md) \- создается атрибут у документа,

•указателю на интерфейс коллекции объектов дерева [IFeatureCollection](ksfeaturecollection.md) \- атрибут групповой,

•указателю на интерфейс объекта дерева [IFeature](ksfeature.md) \- атрибут у определенного объекта.

3\. Атрибут можно добавить ко всем объектам дерева построений, кроме верхнего компонентов, сопряжений, группы сопряжений.

4\. sourcePart - может быть:

•NULL - атрибут будет создан в текущем документе,

•указателю на интерфейс детали или подсборки вставленной в сборку [IPart](kspart.md) \- атрибут будет создан в документе-источнике,

•если sourcePart == pObj создается атрибут документа в источнике.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |