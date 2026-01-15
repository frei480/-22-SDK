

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IDrawingObject ](idrawingobject.md) > [IDrawingObject - методы ](idrawingobject_methods.md) > [Интерфейс ILayer ](ilayer.md) > [ILayer - свойства ](ilayer_props.md) Visible - Состояние слоя - видимый или погашенный | Scroll [ [ [ ](iview.md "К следующему разделу")](ilayer_props.md "На уровень выше")](ilayer_printable.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilayer.md)

Тип данных: BOOL

Синтаксис Automation:

| Visible = iObject.Visible | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Visible = Visible | Установить свойство ([* ](1.md)) |
| Visible = iObject.GetVisible() | Получить свойство ([**](2.md)) |
| iObject.SetVisible (Visible) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Visible (&Visible) | Получить свойство |
| --- | --- |
| iObject->put_Visible (Visible) | Установить свойство |
  
Примечание:

1\. Позволяет получить и установить свойство слоя - видимый или погашенный.

2\. Свойство вступает в силу после вызова метода [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |