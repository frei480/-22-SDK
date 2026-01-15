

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


| [Структуры параметров и константы](3d_define.md) > [Константы ](bk1803360.md) > [Константы моделей ](bk1853230.md) End_Type - Типы операций выдавливания | Scroll [ [ [ ](bk1806623.md "К следующему разделу")](bk1853230.md "На уровень выше")](ksbooleantype.md "К предыдущему разделу") |
| --- | --- |
  
| etBlind | 0 | строго на глубину |
| --- | --- | --- |
| etThroughAll | 1 | через всю деталь |
| etUpToVertexTo | 2 | на расстояние до вершины |
| etUpToVertexFrom | 3 | на расстояние за вершину |
| etUpToSurfaceTo | 4 | на расстояние до поверхности |
| etUpToSurfaceFrom | 5 | на расстояние за поверхность |
| etUpToNearSurface | 6 | до ближайшей поверхности |
  
Примечание:

1\. При типах выдавливания etUpToVertexTo, etUpToVertexFrom, etUpToSurfaceTo и etUpToSurfaceFrom в методах SetSideParam и GetSideParam параметр depth интерпретируется как глубина, вычитаемая или добавляемая к расстоянию до указанного объекта. Объект, определяющий глубину, задается с помощью метода SetDepthObject.

2\. В API7 соответствуют перечислению [ksEndTypeEnum](ksendtypeenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |