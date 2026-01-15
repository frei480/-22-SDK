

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IDrawingObject ](idrawingobject.md) > [IDrawingObject - методы ](idrawingobject_methods.md) > [Интерфейс IView ](iview.md) > [IView - свойства ](iview_props.md) > [Интерфейс IAssociationView ](iassociationview.md) > [IAssociationView - свойства ](iassociationview_props.md) BaseView - Опорный вид | Scroll [ [ [ ](iassociationview_bendlinesstyle.md "К следующему разделу")](iassociationview_props.md "На уровень выше")](iassociationview_baseobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iassociationview.md)

Тип данных: указатель на интерфейс вида [IView](iview.md)

Синтаксис Automation:

| BaseView = Object.BaseView | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.BaseView = BaseView | Установить свойство ([* ](1.md)) |
| BaseView = Object.GetBaseView() | Получить свойство ([**](2.md)) |
| Object.SetBaseView( BaseView ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_BaseView( &BaseView ) | Получить свойство, |
| --- | --- |
| Object.put_BaseView( BaseView ) | Установить свойство. |
  
Примечание:

Свойство используется при создании проекционного вида.

Позволяет установить вид, относительно которого выполняется производная проекция.

Базовый вид должен быть ассоциативным.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |