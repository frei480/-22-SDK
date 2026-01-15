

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс ITessellation7 ](itessellation7.md) > [ITessellation7 - методы ](itessellation7_methods.md) GetFacetPoints - Получить параметры вершин треагуляционной сетки | Scroll [ [ [ ](itessellation7_getfacetparams.md "К следующему разделу")](itessellation7_methods.md "На уровень выше")](itessellation7_rebuildtessellation.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itessellation7.md)

Синтаксис Automation:

BOOL GetFacetPoints( VARIANT * Points, VARIANT * Indexes, VARIANT * Normals );

Синтаксис COM:

HRESULT GetFacetPoints( VARIANT * Points, VARIANT * Indexes, VARIANT * Normals, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Выходные параметры:

| Points | \- массив SafeArray вещественных чисел - координат вершин триангуляционной сетки, |
| --- | --- |
| Indexes | \- массив SafeArray целых чисел - индексов вершин триангуляционной сетки, |
| Normals | \- массив SafeArray вещественных чисел - нормалей вершин триангуляционной сетки. |
  
Примечание:

1\. В массиве индексов вершин триангуляционной сетки хранятся индексы точек из массива координат точек points. Для получения параметров вершины триангуляционной сетки нужно получить индекс точки из массива indexes.

2\. Координаты точек в массиве points лежат в последовательности x, y, z первой точки, x, y, z второй точки и т.д.

3\. В массиве нормалей вершин триангуляционной сетки координаты нормалей лежат в последовательности x, y, z - нормаль для первой точки, x, y, z- нормаль второй точки и т.д.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |