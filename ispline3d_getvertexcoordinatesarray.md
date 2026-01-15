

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс ISpline3D ](ispline3d.md) > [ISpline3D - методы ](ispline3d_methods.md) GetVertexCoordinatesArray - Получить массив координат и весов вершин в виде SAFEARRAY double - VT_ARRAY | VT_R8 | Scroll [ [ [ ](ispline3d_invertvector.md "К следующему разделу")](ispline3d_methods.md "На уровень выше")](ispline3d_getvector.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispline3d.md)

Синтаксис Automation:

BOOL GetVertexCoordinatesArray( VARIANT * Coordinates,

VARIANT * Weights );

Синтаксис COM:

HRESULT GetVertexCoordinatesArray([out] VARIANT * Coordinates,

[out] VARIANT * Weights,

[out, retval] VARIANT_BOOL * Result);

Входные параметры:

| Coordinates | \- массив SafeArray типа VT_ARRAY | VT_R8 координат точек всех вершин, |
| --- | --- |
| Weights | \- массив SafeArray типа VT_ARRAY | VT_R8 весов каждой из всех вершин. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание.

1\. Параметры Coordinates и Weights не являются обязательными. В функцию достаточно передать один из указателей на VARIANT.

2\. Массивы являются согласованными:

Координаты точек в массиве Coordinates лежат в следующей последовательности: x0, y0, z0, x1, y1, z1 ...xi, yi, zi,

Веса точек в массиве Weights лежат в последовательности: weight0, weight1, ...weighti.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |