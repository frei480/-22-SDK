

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс ISpline3D ](ispline3d.md) > [ISpline3D - свойства ](ispline3d_props.md) CenterPointParams - Получение параметров точки центра кривизны | Scroll [ [ [ ](ispline3d_centerpointtype.md "К следующему разделу")](ispline3d_props.md "На уровень выше")](ispline3d_centerpointassociationobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispline3d.md)

Тип данных: Указатель на интерфейс [IKompasAPIObject](ikompasapiobject.md).

Синтаксис Automation:

| CenterPointParams = Object.CenterPointParams( PointIndex ); | Получить свойство ([* ](1.md)) |
| --- | --- |
| CenterPointParams = Object.GetCenterPointParams( PointIndex ); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_CenterPointParams( PointIndex, &CenterPointParams ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| long PointIndex | \- индекс точки. |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. В зависимости от типа [ISpline3D::CenterPointType](ispline3d_centerpointtype.md), интерфейс параметров должен приводиться к одному из следующих вариантов:

•ksPDisplace - [IPoint3DParamDisplace](ipoint3dparamdisplace.md) (интерфейс параметров пространственной точки, заданной по смещению от опорного объекта),

•ksPIntersect - [IPoint3DParamIntersect](ipoint3dparamintersect.md) (интерфейс параметров пространственной точки, заданной на пересечении опорных объектов),

•ksPCenter - [IPoint3DParamCenter](ipoint3dparamcenter.md) (интерфейс параметров пространственной точки, заданной в центре опорного объекта),

•ksPCurve - [IPoint3DParamCurve](ipoint3dparamcurve.md) (интерфейс параметров пространственной точки, заданной на кривой со смещением),

•ksPSurface - [IPoint3DparamSurface](ipoint3dparamsurface.md) (интерфейс параметров пространственной точки, заданной на поверхности),

•ksPProjection - [IPoint3DParamProjection](ipoint3dparamprojection.md) (интерфейс параметров пространственной точки, заданной проецированием).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |