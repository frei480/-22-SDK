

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IRuledSurface ](iruledsurface.md) > [IRuledSurface - методы ](iruledsurface_methods.md) SetEdgePointParam - Изменение положения точки ребра линейчатой поверхности | Scroll [ [ [ ](iruledsurfacemovement.md "К следующему разделу")](iruledsurface_methods.md "На уровень выше")](iruledsurface_getedgepointparams.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iruledsurface.md)

Синтаксис Automation:

BOOL SetEdgePointParam( long EdgeIndex,

BOOL StartPoint,

double X,

double Y,

double Z,

double * T,

IModelObject * Segment,

IModelObject * AssociateVertex );

Синтаксис COM:

HRESULT SetEdgePointParam( long EdgeIndex,

BOOL StartPoint,

double X,

double Y,

double Z,

double * T,

IModelObject * Segment,

IModelObject * AssociateVertex,

BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры

| EdgeIndex | \- индекс ребра, |
| --- | --- |
| StartPoint | \- начальная или конечная вершина ребра, |
| X, Y, Z | \- координаты точки, |
| T | \- параметр точки на кривой, |
| Segment | \- сегмент направляющей, на котором находится точка, |
| AssociateVertex | \- вершина направляющей, с которой связана вершина ребра. |
  
Метод позволяет задать положение вершины ребра линейчатой поверхности на направляющей.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |