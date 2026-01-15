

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IDrawingObject ](idrawingobject.md) > [IDrawingObject - методы ](idrawingobject_methods.md) > [Интерфейс IView ](iview.md) > [IView - свойства ](iview_props.md) Variable - Получить параметрическую переменную по имени, индексу или указателю на размер | Scroll [ [ [ ](iview_variables.md "К следующему разделу")](iview_props.md "На уровень выше")](iview_scale.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iview.md)

Тип данных: указатель на интерфейс параметрической переменной [IVariable7](ivariable7.md)

Синтаксис Automation:

| Variable = Object.Variable (VARIANT Index) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Variable = Object.GetVariable (VARIANT Index) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Variable(VARIANT Index, &Variable) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index | \- индекс, имя или указатель на размер параметрической переменной. |
| --- | --- |
  
Свойство позволяет получать интерфейс параметрической переменной.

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