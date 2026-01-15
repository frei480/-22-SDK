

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая поверхность в трехмерном пространстве ](bz1748754.md) > [Интерфейсы ksSurface, ISurface ](kssurface.md) > [Параметры NURBS - поверхности (Интерфейсы ksNurbsSurfaceParam, INurbsSurfaceParam) ](ksnurbssurfaceparam.md) > [ksNurbsSurfaceParam - методы ](ksnurbssurfaceparam_methods.md) GetNurbsParams - Получить параметры NURBS-поверхности | Scroll [ [ [ ](ksnurbssurfaceparam_getperiodic.md "К следующему разделу")](ksnurbssurfaceparam_methods.md "На уровень выше")](ksnurbssurfaceparam_getminmaxparameters.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksnurbssurfaceparam.md)

Синтаксис Automation:

BOOL GetNurbsParams( BOOL unClampedV,

BOOL unClampedU,

long * degreeV,

long * degreeU,

long * nPV, long * nPU,

VARIANT * points,

VARIANT * weights,

VARIANT * knotsV,

VARIANT * knotsU );

Синтаксис COM:

BOOL GetNurbsParams( BOOL unClampedV,

BOOL unClampedU,

long * degreeV,

long * degreeU

long * nPV,

long * nPU,

VARIANT * points,

VARIANT * weights,

VARIANT * knotsV,

VARIANT * knotsU );

Входные параметры:

| unClampedV | \- TRUE - вернуть параметры для замкнутого по V представления, \- FALSE - вернуть параметры для разомкнутого по V представления, |
| --- | --- |
| unClampedU | \- TRUE вернуть параметры для замкнутого по U представления, \- FALSE вернуть параметры для разомкнутого по U представления. |
  
Выходные параметры:

| degreeV, degreeU | \- порядок NURBS (степень полинома + 1) по V и U, от 3 до 10, |
| --- | --- |
| nPV, nPU | \- количество точек по V и U, |
| points | \- массив координат вершин - массив SafeArray вещественных чисел VT_ARRAY | VT_R8, |
| weights | \- веса в вершинах - массив SafeArray вещественных чисел VT_ARRAY | VT_R8, |
| knotsV, knotsU | \- узлы точек - массив SafeArray вещественных чисел VT_ARRAY | VT_R8. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |