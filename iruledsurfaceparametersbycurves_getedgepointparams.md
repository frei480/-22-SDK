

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IRuledSurfaceParametersByCurves](iruledsurfaceparametersbycurves.md) > [IRuledSurfaceParametersByCurves - методы](iruledsurfaceparametersbycurves_methods.md) GetEdgePointParams - Получение параметров ребер | Scroll [ [ [ ](iruledsurfaceparametersbycurves_setedgepointparam.md "К следующему разделу")](iruledsurfaceparametersbycurves_methods.md "На уровень выше")](iruledsurfaceparametersbycurves_getedgepointparam.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс](iruledsurfaceparametersbycurves.md)

Синтаксис Automation:

BOOL GetEdgePointParams( VARIANT * Points1, VARIANT * T1, VARIANT * Segments1, VARIANT * AssociateVertexes1, VARIANT * Points2, VARIANT * T2, VARIANT * Segments2, VARIANT * AssociateVertexes2 );

Синтаксис COM:

HRESULT GetEdgePointParams( VARIANT * Points1, VARIANT * T1, VARIANT * Segments1, VARIANT * AssociateVertexes1, VARIANT * Points2, VARIANT * T2, VARIANT * Segments2, VARIANT * AssociateVertexes2, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Выходные параметры

| Points1 | \- точки на первой цепочке кривых, |
| --- | --- |
| T1 | \- параметры кривых первой цепочки, |
| Segments1 | \- сегменты первой цепочки, |
| AssociateVertexes1 | \- ассоциативные вершины первой цепочки, |
| Points2 | \- точки на второй цепочке кривых, |
| T2 | \- параметры кривых второй цепочки, |
| Segments2 | \- сегменты второй цепочки, |
| AssociateVertexes2 | \- ассоциативные вершины второй цепочки. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |