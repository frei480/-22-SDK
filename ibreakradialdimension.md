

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) Интерфейс IBreakRadialDimension | Scroll [ [ [ ](ibreakradialdimension_props.md "К следующему разделу")](bb2356896.md "На уровень выше")](iradialdimension_setbranchparam.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс параметров радиального размера с изломом.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IBreakRadialDimension](ibreakradialdimension.md)

[IDimensionText](idimensiontext.md)

Описание:

Интерфейс позволяет получить и задать свойства радиального размера с изломом.

Интерфейс можно получить у коллекции радиальных размеров с изломом, используя свойство [IBreakRadialDimensions::BreakRadialDimension](ibreakradialdimensions_breakradialdimension.md) или метод [IBreakRadialDimensions::Add](ibreakradialdimensions_add.md).

После задания параметров размера требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

Интерфейс [IDimensionText](idimensiontext.md) является дополнительным. Его можно получить с помощью метода [IUnknown::QueryInterface](recomendation.md). Интерфейс [IDimensionParams](idimensionparams.md) для радиального размер с изломом не поддерживается.

Примечание:

Если при создании размера задать опорный объект [IBreakRadialDimension::BaseObject](ibreakradialdimension_baseobject.md), то координаты центра [IBreakRadialDimension::Xc](ibreakradialdimension_xc.md), [IBreakRadialDimension::Yc](ibreakradialdimension_yc.md) и радиус [IBreakRadialDimension::Radius](ibreakradialdimension_radius.md) задавать не нужно. Данные свойства будут получены с опорного объекта. Свойство [IDimensionText::NominalValue](idimensiontext_nominalvalue.md) возвращает радиус.

В качестве опорного объекта может быть использована окружность или дуга окружности.

Подразделы:

[IBreakRadialDimension - свойства ](ibreakradialdimension_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |