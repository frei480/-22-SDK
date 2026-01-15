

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IConicSurface](iconicsurface.md) > [IConicSurface - методы](iconicsurface_methods.md) GetTrianglePoint - Получить точки треугольников, в которые вписаны начало и конец поверхности конического сечения | Scroll [ [ [ ](iequidistantsurface.md "К следующему разделу")](iconicsurface_methods.md "На уровень выше")](iconicsurface_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iconicsurface.md)

Синтаксис Automation:

BOOL GetTrianglePoint( BOOL BeginSide, ksConicSectionTrianglePointEnum PointIndex, double * X, double * Y, double * Z );

Синтаксис COM:

HRESULT GetTrianglePoint( BOOL BeginSide, ksConicSectionTrianglePointEnum PointIndex, double * X, double * Y, double * Z, BOOL * Result );

Входные параметры:

| BeginSide | \- TRUE - начальная сторона, \- FALSE - конечная сторона, |
| --- | --- |
| PointIndex | \- индекс точки из перечисления [ksConicSectionTrianglePointEnum](ksconicsectiontrianglepointenum.md). |
  
Выходные параметры:

| X, Y, Z | \- координаты точки, |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |