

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) Интерфейс IContour | Scroll [ [ [ ](icontour_props.md "К следующему разделу")](bb2333035.md "На уровень выше")](iraster_setplacement.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс контура.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IContour](icontour.md)

Описание:

Позволяет создавать и редактировать контур.

Примечание:

1\. Интерфейс можно получить у интерфейса мультилинии с помощью свойства [IMultiline::BaseContour](imultiline_basecontour.md).

2\. Интерфейс IContour является дополнительным для интерфейса [IDrawingContour](idrawingcontour.md). Его можно получить с помощью метода [IUnknown::QueryInterface](recomendation.md).

3\. После задания параметров объекта требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md) у мультилинии.

Подразделы:

[IContour - свойства ](icontour_props.md)

[IContour - методы ](icontour_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |