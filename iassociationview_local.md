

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IDrawingObject ](idrawingobject.md) > [IDrawingObject - методы ](idrawingobject_methods.md) > [Интерфейс IView ](iview.md) > [IView - свойства ](iview_props.md) > [Интерфейс IAssociationView ](iassociationview.md) > [IAssociationView - свойства ](iassociationview_props.md) Local - Местный вид | Scroll [ [ [ ](iassociationview_projectionmatrix.md "К следующему разделу")](iassociationview_props.md "На уровень выше")](iassociationview_hiddenlinesvisible.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iassociationview.md)

Тип данных: BOOL

Синтаксис Automation:

| Local = Object.Local | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.Local = Local | Установить свойство ([* ](1.md)) |
| Local = Object.GetLocal() | Получить свойство ([**](2.md)) |
| Object.SetLocal( Local ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Local( &Local ) | Получить свойство, |
| --- | --- |
| Object.put_Local( Local ) | Установить свойство. |
  
Примечание:

Включает полное изображение вида или усеченное (местный вид).

Требует предварительного создания местного вида с помощью команды [IAssociationView::CreateLocalView](iassociationview_createlocalview.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |