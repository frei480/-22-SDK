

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая поверхность в трехмерном пространстве ](bz1748754.md) > [Интерфейсы ksSurface, ISurface ](kssurface.md) > [Параметры NURBS - поверхности (Интерфейсы ksNurbsSurfaceParam, INurbsSurfaceParam) ](ksnurbssurfaceparam.md) > [ksNurbsSurfaceParam - методы ](ksnurbssurfaceparam_methods.md) GetMinMaxParameters - Получить параметры поверхности | Scroll [ [ [ ](ksnurbssurfaceparam_getnurbsparams.md "К следующему разделу")](ksnurbssurfaceparam_methods.md "На уровень выше")](ksnurbssurfaceparam_getedgescount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksnurbssurfaceparam.md)

Синтаксис Automation:

BOOL GetMinMaxParameters (BOOL closedV, BOOL closedU, double * uMin, double * uMax, double * vMin, double * vMax)

Синтаксис COM:

BOOL GetMinMaxParameters (BOOL closedV, BOOL closedU, double * uMin, double * uMax, double * vMin, double * vMax)

Входные параметры:

| closedV | \- TRUE - получение параметров для замкнутого по V представления, \- FALSE - получение параметров для разомкнутого по V представления, |
| --- | --- |
| closedU | \- TRUE - получение параметров для замкнутого по U представления, \- FALSE - получение параметров для разомкнутого по V представления. |
  
Выходные параметры:

| uMin | \- значение минимального параметра по U, |
| --- | --- |
| uMax | \- значение максимального параметра по U, |
| vMin | \- значение минимального параметра по V, |
| vMax | \- значение максимального параметра по V. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |