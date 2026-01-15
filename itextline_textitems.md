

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Текст ](bb2377713.md) > [Интерфейс ITextLine ](itextline.md) > [ITextLine - свойства ](itextline_props.md) TextItems - Массив SAFEARRAY компонентов строки текста | Scroll [ [ [ ](itextline_textlinedata.md "К следующему разделу")](itextline_props.md "На уровень выше")](itextline_textitem.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itextline.md)

Тип данных: VARIANT ( VT_ARRAY|VT_DISPATCH )

Синтаксис Automation:

| TextItems = iObject.TextItems; | Получить свойство([* ](1.md)) |
| --- | --- |
| TextItems = iObject.GetTextItems (); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_TextItems (&TextItems); | Получить свойство |
| --- | --- |
  
Примечание:

Свойство позволяет получить массив SAFEARRAY компонентов строки текста. Это массив интерфейсов [ITextItem](itextitem.md). Если возвращается один объект, то тип VARIANT-а будет VT_DISPATCH, если возвращается несколько объектов, то тип VARIANT-а будет VT_ARRAY | VT_DISPATCH.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |