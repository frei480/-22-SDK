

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IDrawingObject ](idrawingobject.md) > [IDrawingObject - методы ](idrawingobject_methods.md) > [Интерфейс IView ](iview.md) > [IView - свойства ](iview_props.md) Number - Номер вида | Scroll [ [ [ ](iview_objectcount.md "К следующему разделу")](iview_props.md "На уровень выше")](iview_name.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iview.md)

Тип данных: long

Синтаксис Automation:

| Number = iObject.Number | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Number = Number | Установить свойство ([* ](1.md)) |
| Number = iObject.GetNumber() | Получить свойство ([**](2.md)) |
| iObject.SetNumber (Number) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Number (&Number) | Получить свойство |
| --- | --- |
| iObject->put_Number (Number) | Установить свойство |
  
Примечание:

Номер вида "0" зарезервирован для системного вида. Номер должен быть уникальным в документе. Для нового вида, полученного методом [IViews::Add](iviews_add.md), можно задать номер "-1" или не задавать номер. В этом случае при вызове метода [IDrawingObject::Update](idrawingobject_update.md) для данного вида номер будет задан автоматически.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |