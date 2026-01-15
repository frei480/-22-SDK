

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Размеры ](bc2274179.md) Интерфейс IAngleDimension3D | Scroll [ [ [ ](iangledimension3d_props.md "К следующему разделу")](bc2274179.md "На уровень выше")](iradialdimensions3d_add.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс параметров углового размера 3D.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IModelObject](imodelobject.md)

[IAngleDimension3D](iangledimension3d.md)

[IDimensionText](idimensiontext.md)

[IDimensionParams](idimensionparams.md)

Описание:

Интерфейс позволяет получить и задать свойства углового размера в 3D документе.

Интерфейс можно получить у коллекции угловых размеров в 3D документе, используя свойство [IAngleDimensions3D::AngleDimension3D](iangledimensions3d_angledimension3d.md) или метод [IAngleDimensions3D::Add](iangledimensions3d_add.md).

После задания параметров размера требуется вызвать метод [IModelObject::Update](imodelobject_update.md).

Интерфейсы [IDimensionText](idimensiontext.md) и [IDimensionParams](idimensionparams.md) являются дополнительными. Их можно получить с помощью метода [IUnknown::QueryInterface](recomendation.md).

Примечание:

1.При создании углового размера используются прямолинейные и плоские объекты, которые являются сторонами угла.

Прямолинейные объекты:

•отрезок в эскизе,

•сегмент ломаной,

•вспомогательная ось,

•ребро тела или поверхности.

Плоские объекты:

•координатная плоскость,

•вспомогательная плоскость,

•грань тела или поверхности.

2.Свойство [IDimensionText::NominalValue](idimensiontext_nominalvalue.md) возвращает угол.

Подразделы:

[IAngleDimension3D - свойства ](iangledimension3d_props.md)

[IAngleDimension3D - методы ](iangledimension3d_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |