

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая поверхность в трехмерном пространстве ](bz1748754.md) > [Интерфейсы ksSurface, ISurface ](kssurface.md) > [ISurface - методы ](kssurface_methods.md) GetSurfaceParam - Получить параметры плоскости, конуса, цилиндра, тора, сферы, NURBS или NULL | Scroll [ [ [ ](kssurface_gettangentvectoru.md "К следующему разделу")](kssurface_methods.md "На уровень выше")](kssurface_getpoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kssurface.md)

Синтаксис Automation:

LPDISPATCH GetSurfaceParam();

Синтаксис COM:

LPDISPATCH GetSurfaceParam();

Возвращаемое значение:

|  | \- указатель на интерфейс параметра поверхности. |
| --- | --- |
  
Примечание:

В соответствии с типом объекта метод вернет указатель на интерфейс параметра:

| \- плоскости | [ksPlaneParam](ksplaneparam.md) или [IPlaneParam](ksplaneparam.md), |
| --- | --- |
| \- конуса | [ksConeParam](ksconeparam.md) или [IConeParam](ksconeparam.md), |
| \- цилиндра | [ksCylinderParam](kscylinderparam.md) или [ICylinderParam](kscylinderparam.md), |
| \- тора | [ksTorusParam](kstorusparam.md) или [ITorusParam](kstorusparam.md), |
| \- сферы | [ksSphereParam](kssphereparam.md) или [ISphereParam](kssphereparam.md), |
| \- NURBS- поверхности | [ksNurbsSurfaceParam](ksnurbssurfaceparam.md) или [INurbsSurfaceParam](ksnurbssurfaceparam.md). |
  
Зная тип объекта, можно базовый интерфейс привести к конечному (IDispatch или IUnknown). Для определения типа объекта можно воспользоваться методами [IsPlane](kssurface_isplane.md),

[IsCone](kssurface_iscone.md), [IsCylinder](kssurface_iscylinder.md), [IsTorus](kssurface_istorus.md), [IsSphere](kssurface_issphere.md), [IsNurbsSurface](kssurface_isnurbssurface.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |