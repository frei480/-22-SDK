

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) Интерфейс ICentreMarker | Scroll [ [ [ ](icentremarker_props.md "К следующему разделу")](bb3219840.md "На уровень выше")](ibrokenline_y2.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс обозначения центра.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[ICentreMarker](icentremarker.md)

[IAxisLineParam](iaxislineparam.md)

Описание:

Интерфейс позволяет задавать параметры обозначения центра.

Примечание:

1\. Интерфейс можно получить у коллекции обозначений центра, используя свойство [ICentreMarkers::CentreMarker](icentremarkers_centremarker.md) или метод [ICentreMarkers::Add](icentremarkers_add.md).

2\. После задания параметров обозначения центра требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

3\. Посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md) у данного интерфейса можно получить дополнительный интерфейс [IAxisLineParam](iaxislineparam.md).

Подразделы:

[CentreMarker - свойства ](icentremarker_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |