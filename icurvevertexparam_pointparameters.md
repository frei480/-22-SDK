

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс ICurveVertexParam ](icurvevertexparam.md) > [ICurveVertexParam - свойства ](icurvevertexparam_props.md) PointParameters - Интерфейс параметров точки | Scroll [ [ [ ](icurvevertexparam_pointtype.md "К следующему разделу")](icurvevertexparam_props.md "На уровень выше")](icurvevertexparam_index.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icurvevertexparam.md)

Тип данных: Указатель на интерфейс параметров вершины ломанной [IKompasAPIObject](ikompasapiobject.md)

Синтаксис Automation:

| PointParameters = iObject.PointParameters( Index ); | Получить свойство ([* ](1.md)) |
| --- | --- |
| PointParameters = iObject.GetPointParameters( Index ); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_PointParameters( Index, &PointParameters ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index | \- индекс вершины. |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. В зависимости от типа PointType интерфейс параметров должен приводится к одному из следующих вариантов:

•ksPDisplace - [IPoint3DParamDisplace](ipoint3dparamdisplace.md) \- Интерфейс параметров пространственной точки, заданной по смещению от опорного объекта.

•ksPIntersect - [IPoint3DParamIntersect](ipoint3dparamintersect.md) \- Интерфейс параметров пространственной точки, заданной на пересечении опорных объектов.

•ksPCenter - [IPoint3DParamCenter](ipoint3dparamcenter.md) \- Интерфейс параметров пространственной точки, заданной в центре опорного объекта,

•ksPCurve - [IPoint3DParamCurve](ipoint3dparamcurve.md) \- Интерфейс параметров пространственной точки, заданной на кривой со смещением.

•ksPSurface - [IPoint3DparamSurface](ipoint3dparamsurface.md) \- Интерфейс параметров пространственной точки, заданной на поверхности.

•ksPProjection - [IPoint3DParamProjection](ipoint3dparamprojection.md) Интерфейс параметров пространственной точки, заданной проецированием.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |