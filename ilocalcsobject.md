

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [Вспомогательные объекты ](bc1712124.md) Интерфейс ILocalCSObject | Scroll [ [ [ ](ilocalcsobject_props.md "К следующему разделу")](bc1712124.md "На уровень выше")](ilocalcsorientbyobjectparam_setorientationobject.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс подчиненного объекта ЛСК.

Иерархия:

IDispatch

[ILocalCSObject](ilocalcsobject.md)

Описание

Интерфейс является дополнительным для следующих объектов:

•[IPoint3D](ipoint3d.md) \- Точка 3D,

•[IControlPoint](icontrolpoint.md) \- Контрольная точка,

•[IConjunctivePoint](iconjunctivepoint.md) \- Присоединительная точка,

•[ILocalCoordinateSystem - ЛСК,](ilocalcoordinatesystem.md)

•[ISketch](isketch.md)\- Эскиз,

•[ITablePattern](itablepattern.md) \- Массив по таблице,

•[IMeshPointsSurface](imeshpointssurface.md) \- Поверхность по сети точек,

•[ICloudPointsSurface](icloudpointssurface.md) \- Поверхность по пласту (облаку) точек,

•[IImportedSurface](iimportedsurface.md) \- Импортированная поверхность,

•[IArc3D](iarc3d.md) \- 3D дуга,

•[IPolyLine](ipolyline.md) \- Пространственная ломаная,

•[ISpline3D](ispline3d.md) \- Сплайн,

•[IHole3D](ihole3d.md)

Данный интерфейс можно получить от интерфейсов перечисленных объектов посредством вызова метода [IUnknown::QueryInterface](recomendation.md).

Интерфейс позволяет получать и изменять параметры объектов в удобной для этого системе координат. По умолчанию используется СК компонента.

Подразделы:

[ILocalCSObject - свойства ](ilocalcsobject_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |