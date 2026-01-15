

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) Интерфейс IHatch | Scroll [ [ [ ](ihatch_props.md "К следующему разделу")](bb2333035.md "На уровень выше")](iequidistant_setcorner.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс штриховки.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IHatch](ihatch.md)

[IHatchParam](ihatchparam.md)

[IBoundariesObject](iboundariesobject.md)

Описание:

Интерфейс позволяет задавать параметры штриховки.

Примечание:

1\. Интерфейс можно получить у коллекции штриховок, используя свойство [IHatches::Hatch](ihatches_hatch.md) или метод [IHatches::Add](ihatches_add.md).

2\. После задания параметров штриховки требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

3\. Посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md) у данного интерфейса можно получить дополнительные интерфейсы:

•[IHatchParam](ihatchparam.md),

•[IBoundariesObject](iboundariesobject.md).

Подразделы:

[IHatch - свойства ](ihatch_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |