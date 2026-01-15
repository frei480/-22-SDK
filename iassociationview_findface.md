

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IDrawingObject ](idrawingobject.md) > [IDrawingObject - методы ](idrawingobject_methods.md) > [Интерфейс IView ](iview.md) > [IView - свойства ](iview_props.md) > [Интерфейс IAssociationView ](iassociationview.md) > [IAssociationView - методы ](iassociationview_methods.md) FindFace - Найти грань по точке в чертеже | Scroll [ [ [ ](iassociationview_findfaceedges.md "К следующему разделу")](iassociationview_methods.md "На уровень выше")](iassociationview_getprojectionobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iassociationview.md)

Синтаксис Automation:

LPDISPATCH FindFace( double X, double Y, IKompasDocument3D * Document3D );

Синтаксис COM:

HRESULT FindFace( double X, double Y, IKompasDocument3D * Document3D, IModelObject * * Result );

Возвращаемое значение:

|  | \- интерфейс объекта модели [IModelObject](imodelobject.md). |
| --- | --- |
  
Входные параметры:

| X, Y | \- координаты точки, |
| --- | --- |
| Document3D | \- указатель на интерфейс документа [IKompasDocument3D](ikompasdocument3d.md). |
  
Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |