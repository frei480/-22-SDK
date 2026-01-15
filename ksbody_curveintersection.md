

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейс массива трехмерных тел (Интерфейсы ksBodyCollection, IBodyCollection) ](ksbodycollection.md) > [Трехмерное тело (Интерфейсы ksBody, Body) ](ksbody.md) > [IBody - методы ](ksbody_methods.md) CurveIntersection - Рассчитать пересечения с кривой | Scroll [ [ [ ](ksbody_facecollection.md "К следующему разделу")](ksbody_methods.md "На уровень выше")](ksbody_checkintersectionwithbody.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](ksbody.md)

Automation:

BOOL CurveIntersection (LPDISPATCH curve,

LPDISPATCH fases,

LPDISPATCH points);

Синтаксис COM:

BOOL CurveIntersection (LPCURVE3D curve,

LPFACECOLLECTION faces,

LPCOORDINATE3DCOLLECTION points);

Входные параметры:

| curve | \- Указатель на интерфейс 3D кривой [ksCurve3D.](kscurve3d.md) |
| --- | --- |
  
Выходные параметры:

| faces | \- Коллекция граней пересекаемых кривой [ksFaceCollection,](ksfacecollection.md) |
| --- | --- |
| points | \- Коллекция координат точек пересечений [ksCoordinate3dCollection.](kscoordinate3dcollection.md) |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Координаты точек сортируются по параметру кривой t.

2\. Параметры faсes, points являются необязательными.

3\. Заполняются только присланные коллекции.

4\. Интерфейсы коллекций для заполнения нужно получить с помощью функций:

•[ksFaceCollection](ksfacecollection.md), [ksD ocument3D::GetInterface](ksdocument3d_getinterface.md) с параметром o3dType = o3d_faceCollection;

•[ksCoordinate3dCollection](kscoordinate3dcollection.md), [ksDocument3D::GetInterface](ksdocument3d_getinterface.md) с параметром o3dType = o3d_coordinate3dCollection.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |