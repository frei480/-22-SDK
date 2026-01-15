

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [IDrawingObjects ](idrawingobjects.md) > [IDrawingObjects - свойства ](idrawingobjects_props.md) Интерфейс IViews | Scroll [ [ [ ](iviews_props.md "К следующему разделу")](idrawingobjects_props.md "На уровень выше")](ilayers_detach.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс коллекции видов графического документа.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IKompasCollection](ikompascollection.md)

[IDrawingObjects](idrawingobjects.md)

[IViews](iviews.md)

Описание:

Типы видов описаны в перечислении [LtViewType](ltviewtype.md).

В документе типа Фрагмент есть только один системный вид.

В документе типа Чертеж обязательно есть системный вид (только один) и могут быть до 254 видов любого типа из перечисления LtViewType, кроме системного.

Примечание:

Данный интерфейс можно получить от интерфейса менеджера видов и слоев [IViewsAndLayersManager](iviewsandlayersmanager.md) с помощью свойства [IViewsAndLayersManager::Views](iviewsandlayersmanager_views.md).

Подразделы:

[IViews - свойства ](iviews_props.md)

[IViews - методы ](iviews_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |