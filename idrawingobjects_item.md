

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [IDrawingObjects ](idrawingobjects.md) > [IDrawingObjects - свойства ](idrawingobjects_props.md) Item - Объект, заданный по ссылке или по индексу | Scroll [ [ [ ](ilayers.md "К следующему разделу")](idrawingobjects_props.md "На уровень выше")](idrawingobjects_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idrawingobjects.md)

Тип данных: указатель на интерфейс [IDrawingObject](idrawingobject.md)

Синтаксис Automation:

| Item = iObject.Item | Получить свойство ([* ](1.md)) |
| --- | --- |
| Item = iObject.GetItem() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Item (&Item) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index | \- индекс объекта в коллекции, тип VARIANT. |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. В качестве индекса может использоваться индекс элемента в массиве, reference объекта.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |