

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [IDrawingObjects ](idrawingobjects.md) > [IDrawingObjects - свойства ](idrawingobjects_props.md) > [Интерфейс IViews ](iviews.md) > [IViews - методы ](iviews_methods.md) Add - Создать вид (добавляет вид в коллекцию) | Scroll [ [ [ ](iviews_addstandartviews.md "К следующему разделу")](iviews_methods.md "На уровень выше")](iviews_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iviews.md)

Синтаксис Automation:

LPDISPATCH Add (long ViewType);

Синтаксис COM:

HRESULT Add ([in] LtViewType ViewType, [out, retval] IView** Result);

Входные параметры:

| ViewType | \- тип создаваемого вида из перечисления [LtViewType](ltviewtype.md). |
| --- | --- |
  
Возвращаемое значение:

|  | \- Указатель на интерфейс вида [IView](iview.md). |
| --- | --- |
  
Примечание:

1\. Системный вид создается автоматически при создании документа. Создавать второй системный вид (тип vt_System) нельзя.

2\. После вызова этого метода вид будет добавлен в коллекцию, но в документе не появится.

3\. Для отображения вида в документе нужно задать его параметры и вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |