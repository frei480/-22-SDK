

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IDrawingObject ](idrawingobject.md) > [IDrawingObject - методы ](idrawingobject_methods.md) > [Интерфейс IView ](iview.md) > [IView - свойства ](iview_props.md) > [Интерфейс IAssociationView ](iassociationview.md) > [IAssociationView - свойства ](iassociationview_props.md) HiddenLinesStyle - Cтиль невидимых линий | Scroll [ [ [ ](iassociationview_hiddenlinesvisible.md "К следующему разделу")](iassociationview_props.md "На уровень выше")](iassociationview_hiddenlines.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iassociationview.md)

Тип данных: long

Синтаксис Automation:

| HiddenLinesStyle = Object.HiddenLinesStyle | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.HiddenLinesStyle = HiddenLinesStyle | Установить свойство ([* ](1.md)) |
| HiddenLinesStyle = Object.GetHiddenLinesStyle() | Получить свойство ([**](2.md)) |
| Object.SetHiddenLinesStyle( HiddenLinesStyle ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_HiddenLinesStyle( &HiddenLinesStyle ) | Получить свойство, |
| --- | --- |
| Object.put_HiddenLinesStyle( HiddenLinesStyle ) | Установить свойство. |
  
Примечание:

Позволяет установить системный ([ksCurveStyleEnum](kscurvestyleenum.md)) или пользовательский стиль линий для отображения невидимых линий

Для использования данного свойства требуется включение передачи невидимых линий ([IAssociationView::HiddenLines](iassociationview_hiddenlines.md)) и включение отображения невидимых линий ([IAssociationView::HiddenLinesVisible](iassociationview_hiddenlinesvisible.md)).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |