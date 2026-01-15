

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [OpenGL ](ba1848735.md) > [Интерфейс IExternalTessellationObject ](iexternaltessellationobject.md) > [IExternalTessellationObject - методы ](iexternaltessellationobject_methods.md) SetTessellation - Установить параметры триангуляции | Scroll [ [ [ ](iexternaltessellationobject_settextureimage.md "К следующему разделу")](iexternaltessellationobject_methods.md "На уровень выше")](iexternaltessellationobject_setplaces.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iexternaltessellationobject.md)

Синтаксис Automation:

BOOL SetTessellation( VARIANT points,

VARIANT indexes,

VARIANT normals,

VARIANT colors );

Синтаксис COM:

HRESULT SetTessellation( VARIANT points,

VARIANT indexes,

VARIANT normals,

VARIANT colors,

BOOL * Result );

Входные параметры:

| points | \- массив SafeArray VT_ARRAY | VT_R8 координат точек триангуляционной сетки; координаты в массиве лежат в последовательности x0, y0, z0, x1, y1, z1, ... xi, yi, zi, |
| --- | --- |
| indexes | \- массив SafeArray VT_ARRAY | VT_I4 индексов вершин треугольников; по индексу из массива indexes достаются координаты вершин из массива points, |
| normals | \- массив SafeArray VT_ARRAY | VT_R8 единичных векторов нормалей для вершин. Если направление нормалей во всех вершинах совпадают, можно добавить направление только одной нормали. Иначе количество нормалей должно быть равно количеству точек в массиве points, |
| colors | \- массив цветов в точках. Массив может быть не задан - тип VARIANT-а VT_EMPTY. В этом случае используется цвет, заданный функцией SetAdvancedColor. Может быть задан один цвет - тип VARIANT-а VT_I4. Может быть задан цвет для каждой точки - тип VARIANT-а VT_ARRAY | VT_I4. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |