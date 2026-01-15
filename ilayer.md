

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IDrawingObject ](idrawingobject.md) > [IDrawingObject - методы ](idrawingobject_methods.md) Интерфейс ILayer | Scroll [ [ [ ](ilayer_props.md "К следующему разделу")](idrawingobject_methods.md "На уровень выше")](idrawingobject_update.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс слоя графического документа.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[ILayer](ilayer.md)

Описание:

В графическом документе в каждом виде всегда присутствует хотя бы один слой, который создается автоматически при создании документа и нового вида.

Примечание:

Данный интерфейс можно получить через коллекцию слоев [ILayers](ilayers.md) с помощью свойства [ILayers::Layer](ilayers_layer.md), [ILayers::LayerByNumber](ilayers_layerbynumber.md), метода [ILayers::Add](ilayers_add.md), либо с помощью свойства [IDrawingObjects::Item](idrawingobjects_item.md) с последующим приведением к данному интерфейсу с помощью метода IUnknown QueryInterface.

Подразделы:

[ILayer - свойства ](ilayer_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |