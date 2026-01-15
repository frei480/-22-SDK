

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) Интерфейс IColouring | Scroll [ [ [ ](icolouring_props.md "К следующему разделу")](bb2333035.md "На уровень выше")](icircle_yc.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс заливки.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IColouring](icolouring.md)

[IBoundariesObject](iboundariesobject.md)

Описание:

Интерфейс позволяет задавать параметры заливки.

Примечание:

1\. Интерфейс можно получить у коллекции заливок, используя свойство [IColourings::Colouring](icolourings_colouring.md) или метод [IColourings::Add](icolourings_add.md).

2\. После задания параметров штриховки требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

3\. Посредством вызова метода I[Unknown::QueryInterface (const GUID far& iid, void** pif) ](recomendation.md)у данного интерфейса можно получить дополнительный интерфейс [IBoundariesObject](iboundariesobject.md).

Подразделы:

[IColouring - свойства ](icolouring_props.md)

[IColouring - методы ](icolouring_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |