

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IMarkNode ](imarknode.md) > [IMarkNode - методы ](imarknode_methods.md) GetInsertionPoints - Получить координаты точек для вставки дополнительных элементов | Scroll [ [ [ ](bb2391397.md "К следующему разделу")](imarknode_methods.md "На уровень выше")](imarknode_delete.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imarknode.md)

Синтаксис Automation:

BOOL GetInsertionPoints( BOOL LeftJut,

VARIANT * Points,

VARIANT * Directions );

Синтаксис COM:

HRESULT GetInsertionPoints( BOOL LeftJut,

VARIANT * Points,

VARIANT * Directions, BOOL * RetVal );

Входные параметры:

| LeftJut | \- TRUE координаты точек для левого ответвления, \- FALSE - для правого. Для круглой оси нужно передавать LeftJut = TRUE. |
| --- | --- |
  
Выходные параметры:

| Points | \- массив SafeArray типа VT_ARRAY | VT_R8 координат точек для подключения дополнительных узлов марок, |
| --- | --- |
| Directions | \- массив SafeArray типа VT_ARRAY | VT_R8 направлений (углы относительно центра родительского узла). |
  
Возвращаемое значение:

| TRUE | \- координаты получены, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Параметры Points, Directions не являются обязательными.

2\. В функцию достаточно передать один из указателей на VARIANT.

3\. Массивы являются согласованными.

4\. Координаты точек в массиве Points лежат в следующей последовательности: x0, y0, x1, y1, ...xi, yi.

5\. Направления в массиве Directions лежат в последовательности: angle0, angle1, ...anglei.

6\. Значения координат и направлений пересчитываются в зависимости от текущей системы координат для объекта, задаваемой параметром [IDrawingObject::DrawingObjectParamType](idrawingobject_drawingobjectparamtype.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |