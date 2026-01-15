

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelCurve3D ](imodelcurve3d.md) > [Интерфейс IMathCurve3D ](imathcurve3d.md) > [IMathCurve3D - методы ](imathcurve3d_metods.md) GetNurbs3DParams - Параметры Nurbs-представления кривой | Scroll [ [ [ ](imathcurve3d_getpoint.md "К следующему разделу")](imathcurve3d_metods.md "На уровень выше")](imathcurve3d_getnormal.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imathcurve3d.md)

Синтаксис Automation:

BOOL GetNurbs3DParams( BOOL Closed, long * Degree, double * ParamMin, double * ParamMax, VARIANT * Points, VARIANT * Weights, VARIANT * Knots ) ;

Синтаксис COM:

HRESULT GetNurbs3DParams( BOOL Closed, long * Degree, double * ParamMin, double * ParamMax, VARIANT * Points, VARIANT * Weights, VARIANT * Knots, BOOL * Result ) ;

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Closed | \- TRUE - Вернуть параметры для замкнутого представления \- FALSE - Вернуть параметры для разомкнутого представления. |
| --- | --- |
  
Выходные параметры:

| Degree | \- степень, |
| --- | --- |
| ParamMin | \- минимальный параметр кривой, |
| ParamMax | \- максимальный параметр кривой, |
| Points | \- координаты точек в виде массива VT_ARRAY | VT_R8, |
| Weights | \- веса в точках в виде массива VT_ARRAY | VT_R8, |
| Knots | \- массив VT_ARRAY | VT_R8 узлов сплайна. |
  
Версия КОМПАС v22

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |