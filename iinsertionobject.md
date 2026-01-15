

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Вставки видов, фрагментов, OLE объектов ](bb2331024.md) Интерфейс IInsertionObject | Scroll [ [ [ ](iinsertionobject_props.md "К следующему разделу")](bb2331024.md "На уровень выше")](ioledrawingobjects_add.md "К предыдущему разделу") |
| --- | --- |
  
Базовый интерфейс для вставки фрагментов и видов другого чертежа.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IInsertionObject](iinsertionobject.md)

[IInsertionFragment](iinsertionfragment.md)

[IInsertionView](iinsertionview.md)

[IPropertyKeeper](ipropertykeeper.md)

Описание:

Интерфейс позволяет задавать и получать параметры вставки фрагментов и видов другого чертежа.

Примечание:

1\. Интерфейс можно получить у коллекции вставок фрагментов и видов, используя свойство [IInsertionObjects::InsertionObject](iinsertionobjects_insertionobject.md) или метод [IInsertionObjects::Add](iinsertionobjects_add.md).

2\. После задания параметров объекта требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

3\. Посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md) у данного интерфейса можно получить дополнительные интерфейсы:

•[IInsertionFragment](iinsertionfragment.md),

•[IInsertionView](iinsertionview.md),

•[IPropertyKeeper](ipropertykeeper.md).

Подразделы:

[IInsertionObject - свойства ](iinsertionobject_props.md)

[IInsertionObject - методы ](iinsertionobject_methods.md)

[Интерфейс IInsertionFragment ](iinsertionfragment.md)

[Интерфейс IInsertionView ](iinsertionview.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |