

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) Интерфейс IParts7 | Scroll [ [ [ ](iparts7_props.md "К следующему разделу")](bc2609111.md "На уровень выше")](icomponentpositioner7_setdragpoint.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс коллекции компонентов 3D документа.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IModelObjects](imodelobjects.md)

[IParts7](iparts7.md)

Примечание:

1\. Данный интерфейс можно получить от интерфейса [IPart7](ipart7.md), используя свойство [IPart7::Parts](ipart7_parts.md).

2\. Данный интерфейс можно получить от интерфейса [IModelObjects](imodelobjects.md), используя метод IUnknown QueryInterface.

3\. От интерфейса 3D-документа [IKompasDocument3D](ikompasdocument3d.md) может быть получен верхний компонент [IKompasDocument3D::TopPart](ikompasdocument3d_toppart.md), а от полученного верхнего компонента [IPart7](ipart7.md) может быть получена коллекция компонентов [IParts7](iparts7.md) с помощью свойства [IPart7::Parts](ipart7_parts.md). Элементы коллекции-компоненты могут быть получены у коллекции с помощью свойства [IParts7::Part](iparts7_part.md). Либо с помощью свойства [IModelObjects::Item](imodelobjects_item.md) как объекты типа [IModelObject](imodelobject.md) с последующим приведением к типу [IPart7](ipart7.md) через QueryInterface. От каждого элемента коллекции-компонента может быть получена вложенная коллекция компонентов c помощью свойства [IPart7::Parts](ipart7_parts.md). И так далее, пока имеются вложенные коллекции компонентов.

Подразделы:

[IParts7 - свойства ](iparts7_props.md)

[IParts7 - методы ](iparts7_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |