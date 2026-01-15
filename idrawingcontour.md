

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) Интерфейс IDrawingContour | Scroll [ [ [ ](idrawingcontour_props.md "К следующему разделу")](bb2333035.md "На уровень выше")](iconiccurve_setpoint.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс контура.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IDrawingContour](idrawingcontour.md)

[IContour](icontour.md)

Примечание:

1\. Интерфейс позволяет получить и задать свойства объекта "контур".

2\. Получить интерфейс можно, используя свойство [IDrawingContours::DrawingContour](idrawingcontours_drawingcontour.md) или метод [IDrawingContours::Add](idrawingcontours_add.md) интерфейса коллекции контуров.

3\. После задания параметров объекта требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

4\. Интерфейс [IContour](icontour.md) являются дополнительным. Его можно получить с помощью метода [IUnknown::QueryInterface](recomendation.md).

Подразделы:

[IDrawingContour - свойства ](idrawingcontour_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |