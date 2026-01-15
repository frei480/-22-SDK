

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) Интерфейс IExtrusion | Scroll [ [ [ ](iextrusion_props.md "К следующему разделу")](bc2279073.md "На уровень выше")](isurfacethickenings_add.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс операции выдавливания.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IModelObject](imodelobject.md)

[IExtrusion](iextrusion.md)

[IChooseBodies7](ichoosebodies7.md)

[IThinParameters](ithinparameters.md)

[ICutExtrusion](icutextrusion.md)

[IExtrusion1](iextrusion1.md)

Примечание.

1\. Интерфейс можно получить с помощью метода коллекции операций выдавливания [IExtrusions::Add](iextrusions_add.md) или свойства [IExtrusions::Extrusion](iextrusions_extrusion.md).

2\. Посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md) интерфейс позволяет получить следующие дополнительный интерфейсы:

•[IChooseBodies7](ichoosebodies7.md) \- интерфейс для области применения тел в операции,

•[IThinParameters](ithinparameters.md) \- интерфейс параметров тонкой стенки,

•[ICutExtrusion](icutextrusion.md) \- интерфейс операции "Вырезать выдавливанием",

•[IExtrusion1](iextrusion1.md) \- интерфейс параметров элемента выдавливания.

Подразделы:

[IExtrusion - свойства ](iextrusion_props.md)

[IExtrusion - методы ](iextrusion_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |