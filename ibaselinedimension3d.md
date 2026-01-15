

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Размеры ](bc2274179.md) Интерфейс IBaseLineDimension3D | Scroll [ [ [ ](ibaselinedimension3d_props.md "К следующему разделу")](bc2274179.md "На уровень выше")](iarcdimension3d_object.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс параметров линейного размера от отрезка до точки 3D.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IModelObject](imodelobject.md)

[IBaseLineDimension3D](ibaselinedimension3d.md)

[IDimensionText](idimensiontext.md)

[IDimensionParams](idimensionparams.md)

Описание:

Интерфейс позволяет получить и задать свойства линейного размера от отрезка до точки в 3D документе.

Интерфейс можно получить у коллекции линейных размеров в 3D документе, используя свойство [ILineDimensions3D::LineDimension3D](ilinedimensions3d_linedimension3d.md) или метод [ILineDimensions3D::Add](ilinedimensions3d_add.md).

После задания параметров размера требуется вызвать метод [IModelObject::Update](imodelobject_update.md).

Интерфейсы [IDimensionText](idimensiontext.md) и [IDimensionParams](idimensionparams.md) являются дополнительными. Их можно получить с помощью метода [IUnknown::QueryInterface](recomendation.md).

Примечание:

1\. Интерфейс позволяет проставить линейный размер между прямолинейным и точечным объектами. При простановке линейного размера расстояния от ребра до точки в качестве первого объекта можно использовать только прямолинейные объекты, в качестве второго объекта можно использовать только точечные объекты. При простановке линейного размера на плоскости можно использовать и прямолинейные и точечные объекты.

Прямолинейные объекты:

•отрезок в эскизе,

•сегмент ломаной,

•координатная ось,

•вспомогательная ось,

•ребро тела или поверхности.

Точечные объекты:

•точка в эскизе,

•пространственная точка,

•начало координат,

•вершина пространственной кривой,

•вершина тела или поверхности.

2\. Свойство [IDimensionText::NominalValue](idimensiontext_nominalvalue.md) возвращает расстояние.

Подразделы:

[IBaseLineDimension3D - свойства ](ibaselinedimension3d_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |