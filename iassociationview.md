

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IDrawingObject ](idrawingobject.md) > [IDrawingObject - методы ](idrawingobject_methods.md) > [Интерфейс IView ](iview.md) > [IView - свойства ](iview_props.md) Интерфейс IAssociationView | Scroll [ [ [ ](iassociationview_props.md "К следующему разделу")](iview_props.md "На уровень выше")](iview_y.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс ассоциативного вида графического документа.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IView](iview.md)

[IAssociationView](iassociationview.md)

[IHatchParam](ihatchparam.md)

[IAssociationViewElements](iassociationviewelements.md)

Описание:

Типы видов описаны в перечислении [LtViewType](ltviewtype.md).

Примечание:

1\. Данный интерфейс можно получить следующими способами:

•через коллекцию видов [IViews](iviews.md),

•с помощью метода IUnknown QueryInterface от интерфейса [IView](iview.md).

2\. Посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md) интерфейс позволяет получить дополнительные интерфейсы:

•[IHatchParam](ihatchparam.md)

•[IAssociationViewElements](iassociationviewelements.md).

Подразделы:

[IAssociationView - свойства ](iassociationview_props.md)

[IAssociationView - методы ](iassociationview_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |