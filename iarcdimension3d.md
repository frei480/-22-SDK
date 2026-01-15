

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Размеры ](bc2274179.md) Интерфейс IArcDimension3D | Scroll [ [ [ ](iarcdimension3d_props.md "К следующему разделу")](bc2274179.md "На уровень выше")](iangledimension3d_setcenterpoint.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс размера дуги окружности 3D

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IModelObject](imodelobject.md)

[IArcDimension3D](iarcdimension3d.md)

[IDimensionText](idimensiontext.md)

[IDimensionParams](idimensionparams.md)

Описание:

Интерфейс позволяет получить и задать свойства размера размера дуги окружности в 3D документе.

Интерфейс можно получить у коллекции размеров дуг окружностей в 3D документе, используя свойство[ IArcDimensions3D::ArcDimension3D](iarcdimensions3d_arcdimension3d.md) или метод [IArcDimensions3D::Add](iarcdimensions3d_add.md).

После задания параметров размера требуется вызвать метод [IModelObject::Update](imodelobject_update.md).

Интерфейсы [IDimensionText](idimensiontext.md) и [IDimensionParams](idimensionparams.md) являются дополнительными. Их можно получить с помощью метода [IUnknown::QueryInterface](recomendation.md).

Версия: Компас v20

Подразделы:

[IArcDimension3D - свойства ](iarcdimension3d_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |