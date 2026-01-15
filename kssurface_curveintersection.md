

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая поверхность в трехмерном пространстве ](bz1748754.md) > [Интерфейсы ksSurface, ISurface ](kssurface.md) > [ISurface - методы ](kssurface_methods.md) CurveIntersection - Рассчитать пересечения с кривой | Scroll [ [ [ ](kssurface_getarea.md "К следующему разделу")](kssurface_methods.md "На уровень выше")](kssurface_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kssurface.md)

Синтаксис Automation:

BOOL CurveIntersection( LPDISPATCH curve, LPDISPATCH points, BOOL extSurf, BOOL extCurve );

Синтаксис COM:

BOOL CurveIntersection( LPCURVE3D curve, LPCOORDINATE3DCOLLECTION points, BOOL extSurf, BOOL extCurve );

Входные параметры:

| curve | \- указатель на интерфейс 3D кривой [ksCurve3D](kscurve3d.md), |
| --- | --- |
| extSurf | \- TRUE - учитывать продолжение поверхности, \- FALSE - не учитывать продолжение поверхности, |
| extCurve | \- TRUE - учитывать продолжение кривой, \- FALSE - не учитывать продолжение кривой. |
  
Выходные параметры:

| points | \- Коллекция координат точек пересечений [ksCoordinate3dCollection.](kscoordinate3dcollection.md) |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Координаты точек сортируются по параметру кривой t.

2\. Параметр points является необязательным.

3\. Заполняются только присланные коллекции.

4\. Интерфейсы коллекций координат точек [ksCoordinate3dCollection](kscoordinate3dcollection.md) нужно получить с помощью функций [ksDocument3D::GetInterface](ksdocument3d_getinterface.md) с параметром o3dType = o3d_coordinate3dCollection.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |