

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс INurbsSurface ](inurbssurface.md) > [INurbsSurface - методы ](inurbssurface_methods.md) AddBoundary - Добавить границу для NURBS-поверхности | Scroll [ [ [ ](inurbssurface_deleteboundary.md "К следующему разделу")](inurbssurface_methods.md "На уровень выше")](inurbssurface_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](inurbssurface.md)

Синтаксис Automation:

BOOL AddBoundary( BOOL UV, BOOL Closed, long Degree, VARIANT Points, VARIANT Weights, VARIANT Knots, double TMin, double TMax );

Синтаксис COM:

HRESULT AddBoundary( BOOL UV, BOOL Closed, long Degree, VARIANT Points, VARIANT Weights, VARIANT Knots, double TMin, double TMax, BOOL * Res );

Выходные параметры:

| UV | \- TRUE параметры кривой заданы в UV координатах поверхности (2D-Nurbs), \- FALSE параметры заданы 3D координатами (3D-Nurbs). При создании границы выполняется проецирование 3D кривой на поверхность, |
| --- | --- |
| Closed | \- TRUE замкнутое представление \- FALSE - разомкнутое представление, |
| Degree | \- порядок NURBS (степень полинома + 1), от 3 до 10, |
| Points | \- массив SafeArray точек VT_ARRAY | VT_R8, |
| Weights | \- веса, |
| Knots | \- массив SafeArray узлов точек VT_ARRAY | VT_R8, |
| TMin, TMax | \- минимальный и максимальный параметры кривой. |
  
Возвращаемое значение:

| TRUE | \- в случае удачи. |
| --- | --- |
  
Примечание:

Позволяет добавить границу для поверхности.

Граница не должна пересекаться с другими границами данной поверхности.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |