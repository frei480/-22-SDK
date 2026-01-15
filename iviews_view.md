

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [IDrawingObjects ](idrawingobjects.md) > [IDrawingObjects - свойства ](idrawingobjects_props.md) > [Интерфейс IViews ](iviews.md) > [IViews - свойства ](iviews_props.md) View - Вид, заданный по имени, ссылке или по индексу | Scroll [ [ [ ](iviews_viewbynumber.md "К следующему разделу")](iviews_props.md "На уровень выше")](iviews_activeview.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iviews.md)

Тип данных: указатель на интерфейс вида [IView](iview.md)

Синтаксис Automation:

| View = iObject.View (Index) | Получить свойство ([* ](1.md)) |
| --- | --- |
| View = iObject.GetView (Index) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_View (Index, &View) | Получить свойство |
| --- | --- |
  
Входные параметры:

| index | \- индекс вида в коллекции, ссылка на вид или имя вида; тип VARIANT. |
| --- | --- |
  
Примечание:

Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |