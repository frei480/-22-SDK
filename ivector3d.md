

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вектор ](bc2295802.md) Интерфейс IVector3D | Scroll [ [ [ ](ivector3d_props.md "К следующему разделу")](bc2295802.md "На уровень выше")](bc2295802.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс параметров вектора 3D.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IVector3D](ivector3d.md)

Интерфейс позволяет получать параметры вектора 3D.

Интерфейс можно получить:

•у интерфейса массива по сетке с помощью свойств [ILinearPattern::Vector1](ilinearpattern_vector1.md) и [ILinearPattern::Vector2](ilinearpattern_vector2.md);

•у интерфейса локальной системы координат с помощью свойства [ILocalCoordinateSystem::Vector3D](ilocalcoordinatesystem_vector3d.md);

•у интерфейса параметров точки, заданной по смещению от опорного объекта с помощью свойства [IPoint3DParamDisplace::Vector3D](ipoint3dparamdisplace_vector3d.md);

•у интерфейса присоединительной точки с помощью свойства [IConjunctivePoint::Vector3D](iconjunctivepoint_vector3d.md);

•у интерфейса эквидистанты кривой с помощью свойства [IEquidistant3D::Vector3D](iequidistant3d_vector3d.md);

•у интерфейса операции продления поверхности с помощью свойства [IExtensionSurface::BuildingVectorParameters](iextensionsurface_buildingvectorparameters.md);

•у интерфейса линии очерка с помощью свойства [ICurveOutLine::Vector3D](icurveoutline_vector3d.md).

Подразделы:

[IVector3D - свойства ](ivector3d_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |