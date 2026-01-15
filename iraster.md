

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) Интерфейс IRaster | Scroll [ [ [ ](iraster_props.md "К следующему разделу")](bb2333035.md "На уровень выше")](iregularpolygon_setcorner.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс растрового объекта.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IRaster](iraster.md)

[IBoundariesObject](iboundariesobject.md)

Описание:

Интерфейс позволяет задавать параметры растрового объекта.

Примечание:

1\. Интерфейс можно получить у коллекции растровых объектов, используя свойство [IRasters::Raster](irasters_raster.md) или метод [IRasters::Add](irasters_add.md).

2\. После задания параметров растрового объекта требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

3\. Посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md) у данного интерфейса можно получить дополнительный интерфейс [IBoundariesObject](iboundariesobject.md).

4\. Для задания границы обрезки растра нужно использовать [IBoundariesObject::AddBoundaries](iboundariesobject_addboundaries.md). В качестве границы обрезки может быть задан только один замкнутый контур.

Подразделы:

[IRaster - свойства ](iraster_props.md)

[IRaster - методы ](iraster_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |