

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Обозначения ](bc2275772.md) Интерфейс ITolerance3D | Scroll [ [ [ ](itolerance3d_props.md "К следующему разделу")](bc2275772.md "На уровень выше")](irough3d_setshelfposition.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс обозначения допуска формы 3D.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IModelObject](imodelobject.md)

[ITolerance3D](itolerance3d.md)

[IToleranceParam](itoleranceparam.md)

[IBranchs3D](ibranchs3d.md)

[ITable](itable.md)

Примечание:

1\. Интерфейс можно получить у коллекции обозначений допуска формы 3D, используя свойство [ITolerances3D::Tolerance3D](itolerances3d_tolerance3d.md) или метод [ITolerances3D::Add](itolerances3d_add.md).

2\. Посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif) ](recomendation.md)интерфейс позволяет получить следующие дополнительные интерфейсы:

•[IToleranceParam](itoleranceparam.md) \- интерфейс параметров допуска формы,

•[IBranchs3D](ibranchs3d.md) \- интерфейс для работы с ответвлениями в 3D,

•[ITable](itable.md) \- интерфейс таблицы.

3\. После задания параметров обозначения требуется вызвать метод [IModelObject::Update](imodelobject_update.md).

Подразделы:

[ITolerance3D - свойства ](itolerance3d_props.md)

[ITolerance3D - методы ](itolerance3d_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |