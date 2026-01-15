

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции работы с атрибутами ](attribs_fncts_common.md) ksCreateAttr3DExW - Cоздать атрибут по номеру типа атрибута из библиотеки libname (Unicode) | Scroll [ [ [ ](ksdeleteattrrow.md "К следующему разделу")](attribs_fncts_common.md "На уровень выше")](kscreateattr3dex.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksAttributeObject::ksCreateAttr3DEx](ksattributeobject_kscreateattr3dex.md).

Синтаксис Automation:

ksAttribute3D * LIB_FUNC ksCreateAttr3DExW (LPUNKNOWN pObj,

IPart * pSourcePart,

ksAttributeW * attr,

double attrID,

LPWSTR libname);

Входные параметры:

| [pObj](pobj.md) | \- указатель на объект для которого создается атрибут, |
| --- | --- |
| sourcePart | \- указатель на интерфейс вставки детали [IPart](kspart.md), |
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

– NULL или указателю на интерфейс 3d документа [IDocument3D](ksdocument3d.md) \- создается атрибут у документа,

– указателю на интерфейс коллекции объектов дерева [IFeatureCollection](ksfeaturecollection.md) \- атрибут групповой,

– указателю на интерфейс объекта дерева [IFeature](ksfeature.md) \- атрибут у определенного объекта.

3\. Атрибут можно добавить ко всем объектам дерева построений, кроме верхнего компонента, сопряжений, группы сопряжений.

4\. sourcePart - может быть:

– NULL - атрибут будет создан в текущем документе,

– указатель на интерфейс детали или подсборки вставленной в сборку [IPart](kspart.md) \- атрибут будет создан в документе-источнике,

– если sourcePart == pObj, создается атрибут документа в источнике.

5\. При использовании ANSI следует использовать функцию [ksCreateAttr3DEx](kscreateattr3dex.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |