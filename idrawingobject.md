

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) Интерфейс IDrawingObject | Scroll [ [ [ ](bb2327204.md "К следующему разделу")](view_layers.md "На уровень выше")](iviews_addstandartviews.md "К предыдущему разделу") |
| --- | --- |
  
Базовый интерфейс для всех графических объектов.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IDrawingObject1](idrawingobject1.md)

Примечание:

1\. Данный интерфейс является базовым для графических объектов.

2\. Интерфейс можно получить из коллекции графических объектов [IDrawingObjects](idrawingobjects.md) с помощью свойства [IDrawingObjects::Item](idrawingobjects_item.md).

3\. Имея интерфейс IDrawingObject, можно подписаться на события [ksDrawingObjectNotify](ksdrawingobjectnotify.md).

4\. Данный интерфейс может быть получен с помощью метода IUnknown QueryInterface от интерфейса конкретного объекта, например, от интерфейса вида [IView](iview.md), слоя [ILayer](ilayer.md).

5\. Посредством вызова метода [IUnknown::QueryInterface (const GUID far& IID, void** pif) ](recomendation.md)у данного интерфейса можно получить дополнительный интерфейс для графических объектов [IDrawingObject1](idrawingobject1.md).

Подразделы:

[Интерфейс событий для объектов графического документа](bb2327204.md)

[IDrawingObject - свойства ](idrawingobject_props.md)

[IDrawingObject - методы ](idrawingobject_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |