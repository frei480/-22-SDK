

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Текст ](bb2377713.md) Интерфейс IText | Scroll [ [ [ ](itext_props.md "К следующему разделу")](bb2377713.md "На уровень выше")](itabulator_position.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс текста для работы с аннотационными объектами.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IText](itext.md)

Описание:

Интерфейс позволяет получить и отредактировать текст.

Текст имеет стиль. Стиль может быть системным из перечисления [ksTextStyleEnum](kstextstyleenum.md) или пользовательским.

Состоит из строк, которые представлены интерфейсом [ITextLine](itextline.md).

Строки текста состоят из компонент, которые представлены интерфейсом [ITextItem](itextitem.md).

Компонент текста - это часть строки, отличающаяся типом [ksTextItemEnum](kstextitemenum.md) и параметрами шрифта.

Примечание:

Данный интерфейс можно получить как дополнительный через интерфейс [IDrawingText](idrawingtext.md) посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md) или как самостоятельный объект у аннотационных объектов, имеющих тексты (линия-выноска, размер и т.п.).

Подразделы:

[IText - свойства ](itext_props.md)

[IText - методы ](itext_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |