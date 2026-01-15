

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IRuledSurface ](iruledsurface.md) > [IRuledSurface - свойства ](iruledsurface_props.md) Parameters - Получить интерфейс параметров линейчатой поверхности | Scroll [ [ [ ](iruledsurface_methods.md "К следующему разделу")](iruledsurface_props.md "На уровень выше")](iruledsurface_edgescount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itrimmedsurface.md)

Тип данных: Указатель на интерфейс [IKompasAPIObject](ikompasapiobject.md)

Синтаксис Automation:

| Parameters = Object.Parameters | Получить свойство ([* ](1.md)) |
| --- | --- |
| Parameters = Object.GetParameters() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Parameters( &Parameters ) | Получить свойство |
| --- | --- |
  
Примечание

Свойство доступно только для чтения.

В зависимости от выбранного способа построения [IRuledSurface_BuildingType](iruledsurface_buildingtype.md) метод возвращает интерфейсы:

| ksRuledSurfaceByCurves | 0 | [IRuledSurfaceParametersByCurves](iruledsurfaceparametersbycurves.md) \- Линейчатая поверхность по двум кривым |
| --- | --- | --- |
| ksRuledSurfaceBySurfaces | 1 | [IRuledSurfaceParametersByFaces](iruledsurfaceparametersbyfaces.md) \- Линейчатая поверхность по двум поверхностям |
| ksRuledSurfaceByCurveAndSurface | 2 | [IRuledSurfaceParametersByCurveAndFace](iruledsurfaceparametersbycurveandface.md) \- Линейчатая поверхность по кривой и поверхности. |
| ksRuledSurfaceBySurfaceTangentCurve | 3 | [IRuledSurfaceTangentParametersByCurveAndFace](iruledsurfacetangentparametersbycurveandface.md) \- Линейчатая поверхность по кривой с касанием к поверхности. |
| ksRuledSurfaceByCurveAndDir | 4 | [IRuledSurfaceParametersByCurveAndDir](iruledsurfaceparametersbycurveanddir.md) \- Линейчатая поверхность по кривой и направлению |
  
Версия КОМПАС v22

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |