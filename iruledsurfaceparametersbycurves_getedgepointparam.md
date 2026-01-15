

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IRuledSurfaceParametersByCurves](iruledsurfaceparametersbycurves.md) > [IRuledSurfaceParametersByCurves - методы](iruledsurfaceparametersbycurves_methods.md) GetEdgePointParam - Получение параметров точки ребра | Scroll [ [ [ ](iruledsurfaceparametersbycurves_getedgepointparams.md "К следующему разделу")](iruledsurfaceparametersbycurves_methods.md "На уровень выше")](iruledsurfaceparametersbycurves_deleteedge.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс](iruledsurfaceparametersbycurves.md)

Синтаксис Automation:

BOOL GetEdgePointParam( long EdgeIndex, BOOL StartPoint, double * X, double * Y, double * Z, double * T, IModelObject * * Segment, IModelObject * * AssociateVertex );

Синтаксис COM:

HRESULT GetEdgePointParam( long EdgeIndex, BOOL StartPoint, double * X, double * Y, double * Z, double * T, IModelObject * * Segment, IModelObject * * AssociateVertex, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры

| EdgeIndex | \- индекс ребра, |
| --- | --- |
| StartPoint | \- признак начала ребра. |
  
Выходные параметры

| StartPoint | \- признак начала ребра, |
| --- | --- |
| X, Y, Z | \- новые координаты точки, |
| T | \- параметр кривой, |
| Segment | \- сегмент кривой [IModelObject](imodelobject.md), |
| AssociateVertex | \- ассоциативная вершина [IModelObject](imodelobject.md). |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |