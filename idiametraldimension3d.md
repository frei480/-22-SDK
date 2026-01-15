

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Размеры ](bc2274179.md) Интерфейс IDiametralDimension3D | Scroll [ [ [ ](idiametraldimension3d_props.md "К следующему разделу")](bc2274179.md "На уровень выше")](ilinedimension3d_plane.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс параметров диаметрального размера 3D.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IModelObject](imodelobject.md)

[IDiametralDimension3D](idiametraldimension3d.md)

[IDimensionText](idimensiontext.md)

[IDimensionParams](idimensionparams.md)

Описание:

Интерфейс позволяет получить и задать свойства диаметрального размера в 3D документе.

Интерфейс можно получить у коллекции диаметральных размеров, используя свойство [IDiametralDimensions3D::DiametralDimension3D](idiametraldimensions3d_diametraldimension3d.md) или метод [IDiametralDimensions3D::Add](idiametraldimensions3d_add.md).

После задания параметров размера требуется вызвать метод [IModelObject::Update](imodelobject_update.md).

Интерфейсы [IDimensionText](idimensiontext.md) и [IDimensionParams](idimensionparams.md) являются дополнительными. Их можно получить с помощью метода [IUnknown::QueryInterface](recomendation.md).

Примечание:

1\. При создании радиального и диаметрального размеров используются следующие объекты:

•окружность (дуга окружности) в эскизе,

•ребро тела или поверхности, имеющее форму окружности (дуги окружности),

•грань тела или поверхности, имеющая цилиндрическую, коническую, сферическую или тороидальную форму.

При выборе в качестве базового объекта окружности в эскизе размер проставляется в плоскости эскиза.

При выборе в качестве базового объекта ребра тела или поверхности размер проставляется в плоскости, в которой находится выбранное ребро.

Положение размера можно задавать произвольно или фиксировать.

Способы задания произвольного положения размера:

•установите координаты центра с помощью функции [SetCenterPoint](idiametraldimension3d_setcenterpoint.md). Координаты будут спроецированы на ось грани.

•укажите точку на поверхности или ребре с помощью функции [SetSurfacePoint](idiametraldimension3d_setsurfacepoint.md).

Для фиксации положения размера укажите точечный объект или плоский объект, параллельный плоскости простановки размера. Размер будет проставлен в плоскости, проходящей через объект фиксации. Между размером и объектом фиксации формируется ассоциативная связь. Благодаря этой связи размер следует за объектом фиксации при изменении положения последнего.

2\. Свойство [IDimensionText::NominalValue](idimensiontext_nominalvalue.md) возвращает диаметр.

Подразделы:

[IDiametralDimension3D - свойства ](idiametraldimension3d_props.md)

[IDiametralDimension3D - методы ](idiametraldimension3d_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |