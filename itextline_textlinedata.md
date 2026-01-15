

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Текст ](bb2377713.md) > [Интерфейс ITextLine ](itextline.md) > [ITextLine - свойства ](itextline_props.md) TextLineData - Интерфейс дополнительных данных строки | Scroll [ [ [ ](itextline_textlinetype.md "К следующему разделу")](itextline_props.md "На уровень выше")](itextline_textitems.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itextline.md)

Тип данных: [IKompasAPIObject](ikompasapiobject.md)

Синтаксис Automation:

| TextLineData = Object.TextLineData | Получить свойство([* ](1.md)) |
| --- | --- |
| TextLineData = Object.GetTextLineData () | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_TextLineData ( &TextLineData ) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. В зависимости от типа строки [TextLineType](itextline_textlinetype.md) возвращаются следующие значения свойства:

•ksTLText - NULL,

•ksTLVerticalText - указатель на интерфейс [IText](itext.md),

•ksTLFragment - указатель на интерфейс [IInsertionParameters](iinsertionparameters.md),

•ksTLRaster - указатель на интерфейс [IInsertionParameters](iinsertionparameters.md),

•ksTLTable - указатель на интерфейс [ITextTable](itexttable.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |