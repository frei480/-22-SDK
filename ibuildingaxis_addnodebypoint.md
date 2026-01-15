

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IBuildingAxis ](ibuildingaxis.md) > [IBuildingAxis - методы ](ibuildingaxis_methods.md) AddNodeByPoint - Добавить узел марки по координатам | Scroll [ [ [ ](ibuildingaxis_getinsertionpoints.md "К следующему разделу")](ibuildingaxis_methods.md "На уровень выше")](ibuildingaxis_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibuildingaxis.md)

Синтаксис Automation:

LPDISPATCH AddNodeByPoint( ksMarkNodeEnum Type,

double X,

double Y );

Синтаксис COM:

HRESULT AddNodeByPoint( ksMarkNodeEnum Type,

double X,

double Y,

IMarkNode ** PVal );

Входные параметры:

| Type | \- тип узла для марки из [ksMarkNodeEnum](ksmarknodeenum.md), |
| --- | --- |
| X, Y | \- координаты для подключения узла. |
  
Возвращаемое значение:

| Указатель на интерфейс [IMarkNode](imarknode.md) | \- если узел подключен, |
| --- | --- |
| NULL | \- в случае неудачи. |
  
Примечание:

Значения координат и направлений пересчитываются в зависимости от текущей системы координат для объекта, задаваемой параметром [IDrawingObject::DrawingObjectParamType](idrawingobject_drawingobjectparamtype.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |