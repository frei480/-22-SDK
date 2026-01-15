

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelCurve3D ](imodelcurve3d.md) > [Интерфейс IMathCurve3D ](imathcurve3d.md) > [IMathCurve3D - методы ](imathcurve3d_metods.md) NearPointProjection - Получить ближайшую проекцию точки на кривую | Scroll [ [ [ ](bc2229904.md "К следующему разделу")](imathcurve3d_metods.md "На уровень выше")](imathcurve3d_gettangentvector.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imathcurve3d.md)

Синтаксис Automation:

BOOL NearPointProjection( double X, double Y, double Z, double * T, BOOL Ext );

Синтаксис COM:

HRESULT NearPointProjection( double X, double Y, double Z, double * T, BOOL Ext, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| X, Y, Z | \- координаты исходной пространственной точки, |
| --- | --- |
| Ext | \- если проекция точки вне кривой, |
| TRUE | \- проецировать на продолжение кривой, |
| FALSE | \- найти ближайшую граничную точку кривой. Если проекция точки внутри кривой, значение этого параметра не учитывается. |
  
Выходные параметры:

| T | \- параметрические координаты точки на кривой. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |