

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IDrawingContours ](idrawingcontours.md) > [IDrawingContours - свойства ](idrawingcontours_props.md) DrawingContour - Контур, заданный по индексу | Scroll [ [ [ ](idrawingcontours_methods.md "К следующему разделу")](idrawingcontours_props.md "На уровень выше")](idrawingcontours_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idrawingcontours.md)

Тип данных: указатель на интерфейс контура [IDrawingContour](idrawingcontour.md)

Синтаксис Automation:

| DrawingContour = iObject.DrawingContour( Index ); | Получить свойство([* ](1.md)) |
| --- | --- |
| DrawingContour = iObject.GetDrawingContour( Index ); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_DrawingContour( Index, &DrawingContour ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index (Variant) | \- Индекс узла в коллекции. Поддерживаются следующие типы: \- VT_I4 - индекс линии разреза/сечения. |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. В качестве индекса может использоваться индекс в коллекции и reference объекта.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |