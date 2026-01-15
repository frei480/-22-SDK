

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IBuildingAxis ](ibuildingaxis.md) > [IBuildingAxis - методы ](ibuildingaxis_methods.md) GetNodeByPoint - Получить узел марки по координатам | Scroll [ [ [ ](iarcaxis.md "К следующему разделу")](ibuildingaxis_methods.md "На уровень выше")](ibuildingaxis_getinsertionpoints.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibuildingaxis.md)

Синтаксис Automation:

LPDISPATCH GetNodeByPoint( double X, double Y, double Limit );

Синтаксис COM:

HRESULT GetNodeByPoint( double X, double Y, double Limit, IMarkNode ** PVal );

Входные параметры:

| X, Y | \- координаты точки, |
| --- | --- |
| Limit | \- максимальное расстояние от точки до узла при поиске. |
  
Возвращаемое значение:

| Указатель на интерфейс [IMarkNode](imarknode.md) | \- если узел найден, |
| --- | --- |
| NULL | \- в случае неудачи. |
  
Примечание:

1\. Значения координат и направлений пересчитываются в зависимости от текущей системы координат для объекта, задаваемой параметром [IDrawingObject::DrawingObjectParamType](idrawingobject_drawingobjectparamtype.md)

2\. Подключить узел можно только к точкам подключения, координаты которых возвращаются функциями [IBuildingAxis::GetInsertionPoints](ibuildingaxis_getinsertionpoints.md) и [IMarkNode::GetInsertionPoints](imarknode_getinsertionpoints.md).

3\. После добавления узла координаты и список доступных точек для подключения новых узлов может измениться.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |