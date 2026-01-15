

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3D ](ipoint3d.md) > [IPoint3D - свойства ](ipoint3d_props.md) Parameters - Интерфейс параметров точки | Scroll [ [ [ ](ipoint3d_parametertype.md "К следующему разделу")](ipoint3d_props.md "На уровень выше")](ipoint3d_associationobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipoint3d.md)

Тип данных: указатель на интерфейс объекта [IKompasAPIObject](ikompasapiobject.md)

Синтаксис Automation:

| Parameters = iObject.Parameters; | Получить свойство ([* ](1.md)) |
| --- | --- |
| Parameters = iObject.GetParameters(); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Parameters( &Parameters ); | Получить свойство |
| --- | --- |
  
Примечание.

В зависимости от типа [IPoint3D::ParameterType](ipoint3d_parametertype.md), интерфейс параметров должен приводиться к одному из следующих вариантов:

•ksPDisplace - [IPoint3DParamDisplace](ipoint3dparamdisplace.md) \- Интерфейс параметров пространственной точки, заданной по смещению от опорного объекта,

•ksPIntersect - [IPoint3DParamIntersect](ipoint3dparamintersect.md) \- Интерфейс параметров пространственной точки, заданной на пересечении опорных объектов,

•ksPCenter - [IPoint3DParamCenter](ipoint3dparamcenter.md) \- Интерфейс параметров пространственной точки, заданной в центре опорного объекта,

•ksPCurve - [IPoint3DParamCurve](ipoint3dparamcurve.md) \- Интерфейс параметров пространственной точки, заданной на кривой со смещением,

•ksPSurface - [IPoint3DparamSurface](ipoint3dparamsurface.md) \-  Интерфейс параметров пространственной точки, заданной на поверхности,

•ksPProjection - [IPoint3DParamProjection](ipoint3dparamprojection.md) \- Интерфейс параметров пространственной точки, заданной проецированием,

•ksPBetweenPoints - [IPoint3DParamBetweenPoints](ipoint3dparambetweenpoints.md) \- Интерфейс параметров пространственной точки между точками.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |