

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) Интерфейс IArcDimension | Scroll [ [ [ ](iarcdimension_props.md "К следующему разделу")](bb2356896.md "На уровень выше")](ibreakangledimension.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс параметров размера дуги окружности.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IArcDimension](iarcdimension.md)

[IDimensionText](idimensiontext.md)

[IDimensionParams](idimensionparams.md)

Описание:

Интерфейс позволяет получить и задать свойства размера дуги окружности.

Интерфейс можно получить у коллекции размеров дуг окружностей, используя свойство [IArcDimensions::ArcDimension](iarcdimensions_arcdimension.md) или метод [IArcDimensions::Add](iarcdimensions_add.md).

После задания параметров размера требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

Интерфейсы [IDimensionText](idimensiontext.md) и [IDimensionParams](idimensionparams.md) являются дополнительными. Их можно получить с помощью метода [IUnknown::QueryInterface](recomendation.md).

Примечание:

1\. Свойство [IDimensionText::NominalValue](idimensiontext_nominalvalue.md) возвращает длину дуги.

2\. Если при создании размера задать опорный объект [IArcDimension::BaseObject](iarcdimension_baseobject.md), то значения свойств [IArcDimension::Xc](iarcdimension_xc.md), [IArcDimension::Yc](iarcdimension_yc.md), [IArcDimension::X1](iarcdimension_x1.md), [IArcDimension::Y1](iarcdimension_y1.md), [IArcDimension::X2](iarcdimension_x2.md), [IArcDimension::Y2](iarcdimension_y2.md), [IArcDimension::Direction](iarcdimension_direction.md) задавать не нужно. Данные свойства будут получены с исходных объектов. В качестве базового объекта может использоваться дуга окружности.

Подразделы:

[IArcDimension - свойства ](iarcdimension_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |