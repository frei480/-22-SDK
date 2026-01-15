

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс ICurve2D ](icurve2d.md) > [ICurve2D - методы ](icurve2d_methods.md) IntersectEx - Пересечение двух кривых | Scroll [ [ [ ](icurve2d_movepoint.md "К следующему разделу")](icurve2d_methods.md "На уровень выше")](icurve2d_intersect.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icurve2d.md)

Синтаксис Automation:

BOOL IntersectEx( ICurve2D * Curve2, double Epsilon, BOOL TouchInclude, VARIANT * Points, VARIANT * T1, VARIANT * T2, VARIANT * IntectForm );

Синтаксис COM:

HRESULT IntersectEx( ICurve2D * Curve2, double Epsilon, BOOL TouchInclude, VARIANT * Points, VARIANT * T1, VARIANT * T2, VARIANT * IntectForm, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Curve2 | \- вторая кривая [ICurve2D](icurve2d.md), |
| --- | --- |
| Epsilon | \- погрешность вычисления, |
| TouchInclude | \- возвращать точки касания. |
  
Выходные параметры:

| Points | \- массив SAFEARRAY точек VT_ARRAY | VT_R8, |
| --- | --- |
| T1 | \- массив SAFEARRAY параметров для первой кривой VT_ARRAY | VT_R8, |
| T2 | \- массив SAFEARRAY параметров для первой кривой VT_ARRAY | VT_R8, |
| IntectForm | \- массив SAFEARRAY типов самопересечения из перечисления [ksCurvesIntersectFormEnum](kscurvesintectformenum.md) VT_ARRAY | VT_I4 . |
  
Версия КОМПАС v22

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |