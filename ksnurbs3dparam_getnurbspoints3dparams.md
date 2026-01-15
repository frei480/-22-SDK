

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая кривая в трехмерном пространстве (Интерфейсы ksCurve3D, ICurve3D) ](kscurve3d.md) > [Параметры трехмерных NURBS (Интерфейсы ksNurbs3dParam,INurbs3dParam) ](ksnurbs3dparam.md) > [INurbs3dParam - методы ](ksnurbs3dparam_methods.md) GetNurbsPoints3DParams - Получить параметры точек для Nurbs 3D | Scroll [ [ [ ](ksnurbs3dparam_nurbsknotcollection.md "К следующему разделу")](ksnurbs3dparam_methods.md "На уровень выше")](ksnurbs3dparam_getminmaxparameters.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksnurbs3dparam.md)

Синтаксис Automation:

BOOL GetNurbsPoints3DParams( BOOL unClamped, VARIANT * points, VARIANT * weights, VARIANT * knots );

Синтаксис COM:

BOOL GetNurbsPoints3DParams( BOOL unClamped, VARIANT * points, VARIANT * weights, VARIANT * knots );

Входные параметры:

| unClamped | \- true - вернуть параметры точек для замкнутого представления, \- false - вернуть параметры точек для разомкнутого представления. |
| --- | --- |
  
Выходные параметры:

| points | \- координаты точек - массив SafeArray вещественных чисел VT_ARRAY | VT_R8, |
| --- | --- |
| weights | \- веса точек - массив SafeArray вещественных чисел VT_ARRAY | VT_R8, |
| knots | \- узлы точек - массив SafeArray вещественных чисел VT_ARRAY | VT_R8. |
  
Примечания:

Координаты точек в полученном массиве лежат в следующей последовательности:

x0, y0, z0, x1, y1, z1, ...xi, yi, zi.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |