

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Текст ](bb2377713.md) Интерфейс ITextLine | Scroll [ [ [ ](itextline_props.md "К следующему разделу")](bb2377713.md "На уровень выше")](itextitem_update.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс строки текста.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[ITextLine](itextline.md)

Описание:

Интерфейс позволяет получить и отредактировать строку текста.

Строка может иметь стиль, отличающийся от стиля текста. Стиль может быть системным из перечисления [ksTextStyleEnum](kstextstyleenum.md) или пользовательским.

Строки текста состоят из компонентов, которые представлены интерфейсом [ITextItem](itextitem.md).

Компонент - это часть строки, отличающаяся типом [ksTextItemEnum](kstextitemenum.md) и параметрами шрифта.

Примечание:

Данный интерфейс можно получить через интерфейс [IText](itext.md), используя свойство [IText::TextLine](itext_textline.md).

Подразделы:

[ITextLine - свойства ](itextline_props.md)

[ITextLine - методы ](itextline_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |