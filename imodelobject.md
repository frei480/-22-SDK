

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [3D-объект ](bc2229904.md) Интерфейс IModelObject | Scroll [ [ [ ](imodelobject_props.md "К следующему разделу")](bc2229904.md "На уровень выше")](bc2229904.md "К предыдущему разделу") |
| --- | --- |
  
Базовый интерфейс для всех модельных объектов.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IModelObject](imodelobject.md)

Примечание:

1\. Данный интерфейс является базовым для модельных объектов.

2\. Интерфейс можно получить из коллекции модельных объектов [IModelObjects](imodelobjects.md) с помощью свойства [IModelObjects::Item](imodelobjects_item.md).

3\. Интерфейс может быть получен с помощью метода IUnknown QueryInterface от модельного объекта, например, [IPart7](ipart7.md), [IFeature7](ifeature7.md).

4\. Интерфейс может быть получен от интерфейса [IModelContainer](imodelcontainer.md) с помощью свойства [IModelContainer::Objects](imodelcontainer_objects.md) из массива SAFEARRAY типа VT_ARRAY|VT_DISPATCH с преобразованием от интерфейса IDispatch к IModelObject c помощью метода IUnknown QueryInterface.

5\. Интерфейс может быть получен от интерфейса [IFeature7](ifeature7.md) с помощью свойства [IFeature7::ModelObjects](ifeature7_modelobjects.md) из массива SAFEARRAY типа VT_ARRAY|VT_DISPATCH с преобразованием от интерфейса IDispatch к IModelObject c помощью метода IUnknown QueryInterface.

6\. Имеет дополнительный интерфейс [IColorParam7](icolorparam7.md), который можно получить с помощью метода [IUnknown::QueryInterface](recomendation.md).

Подразделы:

[IModelObject - свойства ](imodelobject_props.md)

[IModelObject - методы ](imodelobject_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |