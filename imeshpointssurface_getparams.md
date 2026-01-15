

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IMeshPointsSurface ](imeshpointssurface.md) > [IMeshPointsSurface - методы ](bc2291576.md) GetParams - Получить параметры поверхности | Scroll [ [ [ ](imeshpointssurface_getpoint.md "К следующему разделу")](bc2291576.md "На уровень выше")](imeshpointssurface_endpointsseries.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](imeshpointssurface.md)

Синтаксис Automation:

BOOL GetParams( BOOL * ClosedV,

BOOL * ClosedU,

long * DegreeV,

long * DegreeU,

long * PointsVCount,

long * PointsUCount,

VARIANT * Points,

VARIANT * Weights );

Синтаксис COM:

HRESULT GetParams( BOOL * ClosedV,

BOOL * ClosedU,

long * DegreeV,

long * DegreeU,

long * PointsVCount,

long * PointsUCount,

VARIANT * Points,

VARIANT * Weights,

BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Выходные параметры:

| ClosedV | признак замкнутости поверхности по V, |
| --- | --- |
| ClosedU | признак замкнутости поверхности по U, |
| DegreeV | порядок сплайна по V, |
| DegreeU | порядок сплайна по U, |
| PointsVCount | количество точек по V, |
| PointsUCount | количество точек по U, |
| Points | массив VT_ARRAY | VT_R8 координат точек, |
| Weights | массив VT_ARRAY | VT_R8 весов точек. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |