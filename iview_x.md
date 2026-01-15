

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IDrawingObject ](idrawingobject.md) > [IDrawingObject - методы ](idrawingobject_methods.md) > [Интерфейс IView ](iview.md) > [IView - свойства ](iview_props.md) X - Координата привязки по X | Scroll [ [ [ ](iview_y.md "К следующему разделу")](iview_props.md "На уровень выше")](iview_visible.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iview.md)

Тип данных: double

Синтаксис Automation:

| X = iObject.X | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.X = X | Установить свойство ([* ](1.md)) |
| X = iObject.GetX() | Получить свойство ([**](2.md)) |
| iObject.SetX (X) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_X (&X) | Получить свойство |
| --- | --- |
| iObject->put_X (X) | Установить свойство |
  
Примечание:

1\. Позволяет получить и установить координату привязки вида по оси X.

2\. Свойство вступает в силу после вызова метода [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |