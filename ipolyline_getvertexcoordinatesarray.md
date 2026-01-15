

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс IPolyLine ](ipolyline.md) > [IPolyLine - методы ](ipolyline_methods.md) GetVertexCoordinatesArray - Получить массив координати радиусов вершин в виде SAFEARRAY double - VT_ARRAY | VT_R8 | Scroll [ [ [ ](ipolyline_readfromfile.md "К следующему разделу")](ipolyline_methods.md "На уровень выше")](ipolyline_flush.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipolyline.md)

Синтаксис Automation:

BOOL GetVertexCoordinatesArray( VARIANT * Coordinates,

VARIANT * Radiuses );

Синтаксис COM:

HRESULT GetVertexCoordinatesArray([out] VARIANT * Coordinates,

[out] VARIANT * Radiuses,

[out, retval] VARIANT_BOOL * Result);

Входные параметры:

| Coordinates | \- массив SafeArray типа VT_ARRAY | VT_R8 координат точек всех вершин, |
| --- | --- |
| Radiuses | \- массив SafeArray типа VT_ARRAY | VT_R8 радиусов при вершинах кривой. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание.

1\. Параметры Coordinates и Radiuses не являются обязательными. В функцию достаточно передать один из указателей на VARIANT.

2\. Массивы являются согласованными:

Координаты точек в массиве Coordinates лежат в следующей последовательности: x0, y0, z0, x1, y1, z1 ...xi, yi, zi,

Радиусы при вершинах кривой в массиве Radiuses лежат в последовательности: radius0, radius1, ...radiusi.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |