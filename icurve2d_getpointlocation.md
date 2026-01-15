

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс ICurve2D ](icurve2d.md) > [ICurve2D - методы ](icurve2d_methods.md) GetPointLocation - Положение точки относительно кривой | Scroll [ [ [ ](icurve2d_getselfintersectpoints.md "К следующему разделу")](icurve2d_methods.md "На уровень выше")](icurve2d_getnurbsparams.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icurve2d.md)

Синтаксис Automation:

ksPointLocationTypeEnum GetPointLocation( double X, double Y );

Синтаксис COM:

HRESULT GetPointLocation( double X, double Y, ksPointLocationTypeEnum * Result );

Возвращаемое значение:

| Result | \- положение двумерной точки относительно двумерной кривой [ksPointLocationTypeEnum](kspointlocationtypeenum.md). |
| --- | --- |
  
Входные параметры:

| X | \- первая координата точки, |
| --- | --- |
| Y | \- вторая координата точки. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |