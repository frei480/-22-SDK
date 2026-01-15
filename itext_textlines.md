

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Текст ](bb2377713.md) > [Интерфейс IText ](itext.md) > [IText - свойства ](itext_props.md) TextLines - Массив SAFEARRAY строк текста | Scroll [ [ [ ](itext_methods.md "К следующему разделу")](itext_props.md "На уровень выше")](itext_textline.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itext.md)

Тип данных: VARIANT ( VT_ARRAY|VT_DISPATCH )

Синтаксис Automation:

| TextLines = iObject.TextLines; | Получить свойство([* ](1.md)) |
| --- | --- |
| TextLines = iObject.GetTextLines(); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_TextLines(&TextLines); | Получить свойство |
| --- | --- |
  
Примечание:

Свойство позволяет получить массив SAFEARRAY строк текста. Это массив интерфейсов [ITextLine](itextline.md). Если возвращается один объект, то тип VARIANT-а будет VT_DISPATCH, если возвращается несколько объектов, то тип VARIANT-а будет VT_ARRAY | VT_DISPATCH.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |