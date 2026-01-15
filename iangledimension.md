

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) Интерфейс IAngleDimension | Scroll [ [ [ ](iangledimension_props.md "К следующему разделу")](bb2356896.md "На уровень выше")](iradialdimensions_add.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс параметров углового размера.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IAngleDimension](iangledimension.md)

[IDimensionText](idimensiontext.md)

[IDimensionParams](idimensionparams.md)

Описание:

Интерфейс позволяет получить и задать свойства углового размера.

Интерфейс можно получить у коллекции угловых размеров, используя свойство [IAngleDimensions::AngleDimension](iangledimensions_angledimension.md) или метод [IAngleDimensions::Add](iangledimensions_add.md).

После задания параметров размера требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

Интерфейсы [IDimensionText](idimensiontext.md) и [IDimensionParams](idimensionparams.md) являются дополнительными. Их можно получить с помощью метода [IUnknown::QueryInterface](recomendation.md).

Примечание:

Если при создании размера задать опорные объекты [IAngleDimension::BaseObject1](iangledimension_baseobject1.md), [IAngleDimension::BaseObject2](iangledimension_baseobject2.md), то координаты центра [IAngleDimension::Xc](iangledimension_xc.md), [IAngleDimension::Yc](iangledimension_yc.md), радиус [IAngleDimension::Radius](iangledimension_radius.md), [IAngleDimension::X1](iangledimension_x1.md), [IAngleDimension::Y1](iangledimension_y1.md), [IAngleDimension::X2](iangledimension_x2.md), [IAngleDimension::Y2](iangledimension_y2.md), задавать не нужно. Данные свойства будут получены с опорного объекта.

В качестве базовых объектов могут использоваться отрезки. Для углового размера второй опорный объект задает направление второй выносной линии. Для углового размера с обрывом второй опорный объект задает ось симметрии (биссектрису угла).

Свойство [IDimensionText::NominalValue](idimensiontext_nominalvalue.md) возвращает угол.

Подразделы:

[IAngleDimension - свойства ](iangledimension_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |