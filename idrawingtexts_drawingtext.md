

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) > [Коллекции обозначений ](bb3219842.md) > [Интерфейс IDrawingTexts ](idrawingtexts.md) > [IDrawingTexts - свойства ](idrawingtexts_props.md) DrawingText - Текст на чертеже, заданный по индексу | Scroll [ [ [ ](idrawingtexts_methods.md "К следующему разделу")](idrawingtexts_props.md "На уровень выше")](idrawingtexts_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](idrawingtexts.md).

Тип данных: указатель на интерфейс текста на чертеже [IDrawingText](idrawingtext.md)

Синтаксис Automation:

| DrawingText = iObject.DrawingText(Index); | Получить свойство([* ](1.md)) |
| --- | --- |
| DrawingText = iObject.GetDrawingText(Index); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_DrawingText(Index, &DrawingText); | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index (Variant) | \- Индекс текста в коллекции. Поддерживаются следующие типы: \- VT_I4 - индекс объекта, \- reference объекта. |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. В случае неудачи получения свойства, возвращаемое значение NULL.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |