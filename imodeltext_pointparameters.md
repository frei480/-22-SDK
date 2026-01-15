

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Тексты ](bc3335025.md) > [Интерфейс IModelText ](imodeltext.md) > [IModelText - свойства ](imodeltext_propers.md) PointParameters - Получить интерфейс параметров точки | Scroll [ [ [ ](imodeltext_text.md "К следующему разделу")](imodeltext_propers.md "На уровень выше")](imodeltext_pointparametertype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imodeltext.md)

Тип данных: Указатель на интерфейс [IKompasAPIObject](ikompasapiobject.md)

Синтаксис Automation:

| PointParameters = Object.PointParameters | Получить свойство ([* ](1.md)) |
| --- | --- |
| PointParameters = Object.GetPointParameters() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_PointParameters( &PointParameters ) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. В зависимости от типа PointType интерфейс параметров должен приводится к одному из следующих вариантов:

•ksPDisplace - [IPoint3DParamDisplace](ipoint3dparamdisplace.md) \- интерфейс параметров пространственной точки, заданной по смещению от опорного объекта.

•ksPIntersect - [IPoint3DParamIntersect](ipoint3dparamintersect.md) \- интерфейс параметров пространственной точки, заданной на пересечении опорных объектов.

•ksPCenter - [IPoint3DParamCenter](ipoint3dparamcenter.md) \- интерфейс параметров пространственной точки, заданной в центре опорного объекта.

•ksPCurve - [IPoint3DParamCurve](ipoint3dparamcurve.md) \- интерфейс параметров пространственной точки, заданной на кривой со смещением.

•ksPSurface - [IPoint3DparamSurface](ipoint3dparamsurface.md) \- интерфейс параметров пространственной точки, заданной на поверхности.

•ksPProjection - [IPoint3DParamProjection](ipoint3dparamprojection.md) \- интерфейс параметров пространственной точки, заданной проецированием.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |