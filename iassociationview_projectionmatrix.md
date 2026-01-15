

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IDrawingObject ](idrawingobject.md) > [IDrawingObject - методы ](idrawingobject_methods.md) > [Интерфейс IView ](iview.md) > [IView - свойства ](iview_props.md) > [Интерфейс IAssociationView ](iassociationview.md) > [IAssociationView - свойства ](iassociationview_props.md) ProjectionMatrix - Матрица ассоциативного вида | Scroll [ [ [ ](iassociationview_projectionname.md "К следующему разделу")](iassociationview_props.md "На уровень выше")](iassociationview_local.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iassociationview.md)

Тип данных: VARIANT

Синтаксис Automation:

| ProjectionMatrix = Object.ProjectionMatrix | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.ProjectionMatrix = ProjectionMatrix | Установить свойство ([* ](1.md)) |
| ProjectionMatrix = Object.GetProjectionMatrix() | Получить свойство ([**](2.md)) |
| Object.SetProjectionMatrix( ProjectionMatrix ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ProjectionMatrix( &ProjectionMatrix ) | Получить свойство, |
| --- | --- |
| Object.put_ProjectionMatrix( ProjectionMatrix ) | Установить свойство. |
  
Примечание

Матрица представляет собой массив SAFEARRAY double (VT_ARRAY | VT_R8)

В массиве будут лежать 16 элементов, которые представляют собой матрицу размера 4х4.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |