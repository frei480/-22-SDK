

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IDrawingObject ](idrawingobject.md) > [IDrawingObject - методы ](idrawingobject_methods.md) > [Интерфейс IView ](iview.md) > [IView - свойства ](iview_props.md) Comment - Примечание | Scroll [ [ [ ](iview_current.md "К следующему разделу")](iview_props.md "На уровень выше")](iview_color.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iview.md)

Тип данных: BSTR

Синтаксис Automation:

| Comment = iObject.Comment | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Comment = Comment | Установить свойство ([* ](1.md)) |
| Comment = iObject.GetComment() | Получить свойство ([**](2.md)) |
| iObject.SetComment (Comment) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Comment (&Comment) | Получить свойство |
| --- | --- |
| iObject->put_Comment (Comment) | Установить свойство |
  
Примечание:

1\. Позволяет получить и установить примечание.

2\. Свойство вступает в силу после вызова метода [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |