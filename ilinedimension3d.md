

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Размеры ](bc2274179.md) Интерфейс ILineDimension3D | Scroll [ [ [ ](ilinedimension3d_props.md "К следующему разделу")](bc2274179.md "На уровень выше")](ibaselinedimension3d_object2.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс параметров линейного размера на плоскости 3D.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IModelObject](imodelobject.md)

[ILineDimension3D](ilinedimension3d.md)

[IDimensionText](idimensiontext.md)

[IDimensionParams](idimensionparams.md)

Описание:

Интерфейс позволяет получить и задать свойства линейного размера в 3D документе.

Интерфейс можно получить у коллекции линейных размеров в 3D документе, используя свойство [ILineDimensions3D::LineDimension3D](ilinedimensions3d_linedimension3d.md) или метод [ILineDimensions3D::Add](ilinedimensions3d_add.md).

После задания парамеров размера требуется вызвать метод [IModelObject::Update](imodelobject_update.md).

Интерфейсы [IDimensionText](idimensiontext.md) и [IDimensionParams](idimensionparams.md) являются дополнительными. Их можно получить с помощью метода [IUnknown::QueryInterface](recomendation.md).

Примечание:

В качестве направляющей плоскости можно использовать:

•координатную плоскость,

•вспомогательную плоскость,

•грань тела или поверхности.

Подразделы:

[ILineDimension3D - свойства ](ilinedimension3d_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |