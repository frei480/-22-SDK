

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс ICutUnitMarking ](icutunitmarking.md) > [ICutUnitMarking - методы ](icutunitmarking_methods.md) AddStroke - Добавить штрих | Scroll [ [ [ ](icutunitmarking_deletestroke.md "К следующему разделу")](icutunitmarking_methods.md "На уровень выше")](icutunitmarking_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icutunitmarking.md)

Синтаксис Automation:

BOOL AddStoke( double X,

double Y,

double Length );

Синтаксис COM:

HRESULT AddStoke( double X,

double Y,

double Length,

BOOL * Result );

Входные параметры:

| X, Y | \- координаты точки привязки штриха, |
| --- | --- |
| Length | \- длина. |
  
Возвращаемое значение:

| TRUE | \- штрих добавлен, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Значения координат зависят от текущей системы координат для объекта, задаваемой параметром [IDrawingObject::DrawingObjectParamType](idrawingobject_drawingobjectparamtype.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |