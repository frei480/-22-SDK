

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) Интерфейс IPart7 | Scroll [ [ [ ](ipart7_props.md "К следующему разделу")](bc2609111.md "На уровень выше")](iparts7_saveasdetail.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс компонента 3D документа.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IModelObject](imodelobject.md)

[IPart7](ipart7.md)

[IFeature7](ifeature7.md)

[ISourcePart7Params](isourcepart7params.md)

[ISheetMetalContainer](isheetmetalcontainer.md)

[IModelContainer](imodelcontainer.md)

[IMassInertiaParam7](imassinertiaparam7.md)

[ISymbols3DContainer](isymbols3dcontainer.md)

[IAuxiliaryGeomContainer](iauxiliarygeomcontainer.md)

[IModelObjectNotifyResult](imodelobjectnotifyresult.md)

[IPropertyKeeper](ipropertykeeper.md)

[ISurfaceContainer](isurfacecontainer.md)

Описание:

Посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md) у данного интерфейса можно получить дополнительные интерфейсы компонента:

•интерфейс объекта Дерева построения [IFeature7](ifeature7.md),

•интерфейс параметров компонента в источнике [ISourcePart7Params](isourcepart7params.md).

•интерфейс контейнера объектов гибки [ISheetMetalContainer](isheetmetalcontainer.md),

•интерфейс контейнера трехмерных объектов [IModelContainer](imodelcontainer.md),

•интерфейс массово-центровочных характеристик [IMassInertiaParam7](imassinertiaparam7.md).

•интерфейс контейнера условных обозначений в [3D ISymbols3DContainer](isymbols3dcontainer.md),

•интерфейс контейнера объектов вспомогательной геометрии [IAuxiliaryGeomContainer](iauxiliarygeomcontainer.md),

•интерфейс контейнера поверхностей [ISurfaceContainer](isurfacecontainer.md),

•интерфейс результатов редактирования 3D объекта [IModelObjectNotifyResult](imodelobjectnotifyresult.md),

•интерфейс получения/редактирования значения свойств [IPropertyKeeper,](ipropertykeeper.md)

•интерфейс контейнера объектов измерений и диагностики [IMeasurementContainer](imeasurementcontainer.md).

Примечание.

1\. Компонент может быть получен от интерфейса коллекции компонентов [IParts7](iparts7.md).

2\. Компонент может быть получен от интерфейса [IModelObject](imodelobject.md) или [IFeature7](ifeature7.md),используя метод IUnknown QueryInterface.

3\. Верхний компонент может быть получен от интерфейса 3D-документа [IKompasDocument3D](ikompasdocument3d.md) с помощью свойства [IKompasDocument3D::TopPart](ikompasdocument3d_toppart.md).

4\. От интерфейса 3D-документа [IKompasDocument3D](ikompasdocument3d.md) может быть получен верхний компонент [IKompasDocument3D::TopPart](ikompasdocument3d_toppart.md), а от полученного верхнего компонента [IPart7](ipart7.md) может быть получена коллекция компонентов [IParts7](iparts7.md) с помощью свойства [IPart7::Parts](ipart7_parts.md). Элементы коллекции-компоненты могут быть получены у коллекции с помощью свойства [IParts7::Part](iparts7_part.md). Либо с помощью свойства [IModelObjects::Item](imodelobjects_item.md) как объекты типа [IModelObject](imodelobject.md) с последующим приведением к типу [IPart7](ipart7.md) через QueryInterface. От каждого элемента коллекции-компонента может быть получена вложенная коллекция компонентов c помощью свойства [IPart7::Parts](ipart7_parts.md). И так далее, пока имеются вложенные коллекции компонентов.

Подразделы:

[IPart7 - свойства ](ipart7_props.md)

[IPart7 - методы ](ipart7_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |