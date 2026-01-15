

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IDrawingObject ](idrawingobject.md) > [IDrawingObject - методы ](idrawingobject_methods.md) > [Интерфейс IView ](iview.md) > [IView - свойства ](iview_props.md) > [Интерфейс IAssociationView ](iassociationview.md) > [IAssociationView - методы ](iassociationview_methods.md) CreateLocalView - Местный вид | Scroll [ [ [ ](iassociationview_getprojectionpoint.md "К следующему разделу")](iassociationview_methods.md "На уровень выше")](iassociationview_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iassociationview.md)

Синтаксис Automation:

BOOL CreateLocalView( LPDISPATCH Contour );

Синтаксис COM:

HRESULT CreateLocalView( IDrawingObject * Contour, BOOL * Result );

Входные параметры:

| Contour | \- указатель на замкнутую кривую. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Границей местного вида может являться любой замкнутый контур (окружность, эллипс, замкнутая кривая Безье и т.п.).

Если в опорном виде нет замкнутого контура, создайте его

Необходимым условием корректного построения местного вида является расположение ограничивающего его контура именно в опорном виде.

Переключение между полным и усеченным отображением вида осуществляется с помощью свойства [IAssociationView::Local](iassociationview_local.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |