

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс IMathSurface3D ](imathsurface3d.md) > [IMathSurface3D - методы ](imathsurface3d_methods.md) NearPointProjection - Получить ближайшую проекцию точки на поверхность | Scroll [ [ [ ](imathsurface3d_pointprojection.md "К следующему разделу")](imathsurface3d_methods.md "На уровень выше")](imathsurface3d_neardirectpointprojection.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imathsurface3d.md)

Синтаксис Automation:

BOOL NearPointProjection( double X, double Y, double Z, double * ParamU, double * ParamV, BOOL Ext );

Синтаксис COM:

HRESULT NearPointProjection( double X, double Y, double Z, double * ParamU, double * ParamV, BOOL Ext, BOOL * Result ;

Возвращаемое значение:

| TRUE | \- если проекция точки попала на саму поверхность или если ext равен TRUЕ, |
| --- | --- |
| FALSE | \- если проекция точки не попала на саму поверхность. |
  
Входные параметры:

| X, Y, Z | \- координаты исходной пространственной точки, |
| --- | --- |
| Ext | \- если проекция точки вне поверхности; \- TRUE проецировать на продолжение поверхности, \- FALSE найти ближайшую граничную точку поверхности. |
  
Выходные параметры:

| ParamU, ParamV | \- параметрические координаты точки на поверхности. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |