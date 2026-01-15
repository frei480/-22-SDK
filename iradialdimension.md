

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) Интерфейс IRadialDimension | Scroll [ [ [ ](iradialdimension_props.md "К следующему разделу")](bb2356896.md "На уровень выше")](ilinesegmentandpointdimension_setbaseobjectpoint.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс параметров радиального размера.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IRadialDimension](iradialdimension.md)

[IDimensionText](idimensiontext.md)

[IDimensionParams](idimensionparams.md)

Описание:

Интерфейс позволяет получить и задать свойства радиального размера.

Интерфейс можно получить у коллекции радиальных размеров, используя свойство [IRadialDimensions::RadialDimension](iradialdimensions_radialdimension.md) или метод [IRadialDimensions::Add](iradialdimensions_add.md).

После задания параметров размера требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

Интерфейсы [IDimensionText](idimensiontext.md) и [IDimensionParams](idimensionparams.md) являются дополнительными. Их можно получить с помощью метода [IUnknown::QueryInterface](recomendation.md)

Примечание:

Если при создании размера задать опорный объект [IRadialDimension::BaseObject](iradialdimension_baseobject.md), то координаты центра [IRadialDimension::Xc](iradialdimension_xc.md)[IRadialDimension::Yc](iradialdimension_yc.md) и радиус [IRadialDimension::Radius](iradialdimension_radius.md) задавать не нужно. Данные свойства будут получены с опорного объекта. Свойство [IDimensionText::NominalValue](idimensiontext_nominalvalue.md) возвращает диаметр.

В качестве опорного объекта может быть использована окружность или дуга окружности.

Подразделы:

[IRadialDimension - свойства ](iradialdimension_props.md)

[IRadialDimension - методы ](iradialdimension_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |