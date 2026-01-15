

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс ICurve2D ](icurve2d.md) > [ICurve2D - методы ](icurve2d_methods.md) GetNurbsParams - Получить параметры в NURBS-представлении | Scroll [ [ [ ](icurve2d_getpointlocation.md "К следующему разделу")](icurve2d_methods.md "На уровень выше")](icurve2d_getmetriclength.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icurve2d.md)

Синтаксис Automation:

BOOL GetNurbsParams( BOOL UnClamped,

VARIANT * Points,

VARIANT * Weights,

VARIANT * Knots,

double * TMin,

double * TMax );

Синтаксис COM:

HRESULT GetNurbsParams( BOOL UnClamped,

VARIANT * Points,

VARIANT * Weights,

VARIANT * Knots,

double * TMin,

double * TMax,

BOOL * Result );

Входные параметры:

| UnClamped | \- TRUE - вернуть параметры точек для замкнутого представления, \- FALSE - вернуть параметры точек для разомкнутого представления. |
| --- | --- |
  
Выходные параметры:

| Points | \- SAFEARRAY координат точек VT_ARRAY | VT_R8, |
| --- | --- |
| Weights | \- SAFEARRAY весов точек VT_ARRAY | VT_R8, |
| Knots | \- SAFEARRAY узлов точек VT_ARRAY | VT_R8, |
| TMin | \- минимальный параметр кривой, |
| TMax | \- максимальный параметр кривой. |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет получить параметры кривой в NURBS-представлении.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |