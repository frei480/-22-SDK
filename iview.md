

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IDrawingObject ](idrawingobject.md) > [IDrawingObject - методы ](idrawingobject_methods.md) Интерфейс IView | Scroll [ [ [ ](iview_props.md "К следующему разделу")](idrawingobject_methods.md "На уровень выше")](ilayer_visible.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс вида графического документа.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IView](iview.md)

[IViewDesignation](iviewdesignation.md)

[IDrawingContainer](idrawingcontainer.md)

[IBuildingContainer](ibuildingcontainer.md)

[ISymbols2DContainer](isymbols2dcontainer.md)

[IBreakViewParam](ibreakviewparam.md)

[ICutViewParam](icutviewparam.md)

[IView1](iview1.md)

Описание:

Типы видов описаны в перечислении [LtViewType](ltviewtype.md).

В графическом документе всегда присутствует системный вид, который формируется автоматически при создании документа, и может быть только один. В документе типа Фрагмент может быть только один вид - системный.

Посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md) у данного интерфейса можно получить дополнительные интерфейсы вида:

•Интерфейс обозначения вида [IViewDesignation](iviewdesignation.md).

•Интерфейс контейнера объектов вида графического документа [IDrawingContainer](idrawingcontainer.md).

•Интерфейс контейнера объектов СПДС [IBuildingContainer](ibuildingcontainer.md).

•Интерфейс контейнера условных обозначений [ISymbols2DContainer](isymbols2dcontainer.md).

•Интерфейс параметров разрыва вида [IBreakViewParam](ibreakviewparam.md). Этот интерфейс может быть получен для видов всех типов, кроме системного.

•Интерфейс параметров разреза вида [ICutViewParam](icutviewparam.md). Этот интерфейс может быть получен для видов всех типов, кроме системного.

•Интерфейс для получения коллекции ЛСК и признака редактирования макроэлемента [IView1](iview1.md).

Примечание:

Данный интерфейс можно получить следующими способами:

•через коллекцию видов [IViews](iviews.md),

•с помощью свойства [IViews::View](iviews_view.md), [IViews::ViewByNumber](iviews_viewbynumber.md) или метода [IViews::Add](iviews_add.md), либо с помощью свойства [IDrawingObjects::Item](idrawingobjects_item.md) с последующим приведением к данному интерфейсу с помощью метода IUnknown QueryInterface,

•от интерфейса группы слоев [ILayerGroup](ilayergroup.md) с помощью свойства [ILayerGroup::OwnerView](ilayergroup_ownerview.md),

Подразделы:

[IView - свойства ](iview_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |