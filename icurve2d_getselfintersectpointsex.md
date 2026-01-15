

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс ICurve2D ](icurve2d.md) > [ICurve2D - методы ](icurve2d_methods.md) GetSelfIntersectPointsEx - Получить точки самопересечения | Scroll [ [ [ ](icurve2d_intersect.md "К следующему разделу")](icurve2d_methods.md "На уровень выше")](icurve2d_getselfintersectpoints.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icurve2d.md)

Синтаксис Automation:

BOOL GetSelfIntersectPointsEx( double Epsilon, VARIANT * Points, VARIANT * T, VARIANT * IntectForm );

Синтаксис COM:

HRESULT GetSelfIntersectPointsEx( double Epsilon, VARIANT * Points, VARIANT * T, VARIANT * IntectForm, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Epsilon | \- погрешность вычисления. |
| --- | --- |
  
Выходные параметры:

| Points | \- массив SAFEARRAY точек VT_ARRAY | VT_R8, |
| --- | --- |
| T | \- массив SAFEARRAY параметров кривой VT_ARRAY | VT_R8 |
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