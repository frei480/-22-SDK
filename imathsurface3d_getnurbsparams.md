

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс IMathSurface3D ](imathsurface3d.md) > [IMathSurface3D - методы ](imathsurface3d_methods.md) GetNurbsParams - Получить параметры Nurbs-поверхности | Scroll [ [ [ ](imathsurface3d_getpoint.md "К следующему разделу")](imathsurface3d_methods.md "На уровень выше")](imathsurface3d_getnormal.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imathsurface3d.md)

Синтаксис Automation:

BOOL GetNurbsParams( BOOL ClosedV, BOOL ClosedU, long * DegreeV, long * DegreeU, long * NPV, long * NPU, VARIANT * Points, VARIANT * Weights, VARIANT * KnotsV, VARIANT * KnotsU );

Синтаксис COM:

HRESULT GetNurbsParams( BOOL ClosedV, BOOL ClosedU, long * DegreeV, long * DegreeU, long * NPV, long * NPU, VARIANT * Points, VARIANT * Weights, VARIANT * KnotsV, VARIANT * KnotsU, BOOL * Result ) ;

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| ClosedV | \- TRUE - получение параметров для замкнутого по V представления, FALSE - получение параметров для разомкнутого по V представления, |
| --- | --- |
| ClosedU | TRUE - получение параметров для замкнутого по V представления, FALSE - получение параметров для разомкнутого по V представления. |
  
Выходные параметры:

| DegreeV | \- порядок NURBS по V (степень полинома + 1), от 3 до 10, |
| --- | --- |
| DegreeU | \- порядок NURBS по U (степень полинома + 1), от 3 до 10 |
| NPV | \- количество точек по V, |
| NPU | \- количество точек по U, |
| Points | \- массив SafeArray точек VT_ARRAY | VT_R8, |
| Weights | \- веса, |
| KnotsV | \- массив SafeArray узлов точек по V VT_ARRAY | VT_R8, |
| KnotsU | \- массив SafeArray узлов точек по U VT_ARRAY | VT_R8. |
  
Версия КОМПАС v22

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |