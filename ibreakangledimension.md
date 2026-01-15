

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) > [Интерфейс IAngleDimension ](iangledimension.md) > [IAngleDimension - свойства ](iangledimension_props.md) Интерфейс IBreakAngleDimension | Scroll [ [ [ ](iarcdimension.md "К следующему разделу")](iangledimension_props.md "На уровень выше")](iangledimension_y3.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс параметров углового размера c обрывом.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IAngleDimension](iangledimension.md)

[IBreakAngleDimension](ibreakangledimension.md)

[IDimensionText](idimensiontext.md)

[IDimensionParams](idimensionparams.md)

Описание:

Интерфейс позволяет получить и задать свойства углового размера c обрывом.

Интерфейс можно получить у коллекции угловых размеров, используя свойство [IAngleDimensions::AngleDimension](iangledimensions_angledimension.md) или метод [IAngleDimensions::Add](iangledimensions_add.md).

После задания параметров размера требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

Интерфейсы [IDimensionText](idimensiontext.md) и [IDimensionParams](idimensionparams.md) являются дополнительными. Их можно получить с помощью метода [IUnknown::QueryInterface](recomendation.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |