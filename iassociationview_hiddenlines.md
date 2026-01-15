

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IDrawingObject ](idrawingobject.md) > [IDrawingObject - методы ](idrawingobject_methods.md) > [Интерфейс IView ](iview.md) > [IView - свойства ](iview_props.md) > [Интерфейс IAssociationView ](iassociationview.md) > [IAssociationView - свойства ](iassociationview_props.md) HiddenLines - Передавать невидимые линии в вид | Scroll [ [ [ ](iassociationview_hiddenlinesstyle.md "К следующему разделу")](iassociationview_props.md "На уровень выше")](iassociationview_explodedview.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iassociationview.md)

Тип данных: long

Синтаксис Automation:

| HiddenLines = Object.HiddenLines | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.HiddenLines = HiddenLines | Установить свойство ([* ](1.md)) |
| HiddenLines = Object.GetHiddenLines() | Получить свойство ([**](2.md)) |
| Object.SetHiddenLines( HiddenLines ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_HiddenLines( &HiddenLines ) | Получить свойство, |
| --- | --- |
| Object.put_HiddenLines( HiddenLines ) | Установить свойство. |
  
Позволяет получить и установить признак отображения невидимых линий при проецировании.

Примечание:

Невидимые линии хранятся в виде вне зависимости от того, включена их отрисовка или нет ([IAssociationView::HiddenLinesVisible](iassociationview_hiddenlinesvisible.md)).

Если отрисовка этих линий не требуется, отключите опцию Невидимые линии — это уменьшит размер файла чертежа.

Рекомендуется отключать опцию Невидимые линии при построении ассоциативных видов сборок, содержащих более 1000 компонентов.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |