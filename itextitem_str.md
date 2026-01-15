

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Текст ](bb2377713.md) > [Интерфейс ITextItem ](itextitem.md) > [ITextItem - свойства ](itextitem_props.md) Str - Текстовое значение компоненты текста | Scroll [ [ [ ](itextitem_symbolfontname.md "К следующему разделу")](itextitem_props.md "На уровень выше")](itextitem_sizefactor.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itextitem.md)

Тип данных: BSTR(строка)

Синтаксис Automation:

| Str = iObject.Str; | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.Str = Str; | Установить свойство ([* ](1.md)) |
| Str = iObject.GetStr(); | Получить свойство ([**](2.md)) |
| iObject.SetStr(Str); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Str(&Str); | Получить свойство |
| --- | --- |
| iObject->put_Str(Str); | Установить свойство |
  
Примечание:

1\. Свойство позволяет установить и получить текст в виде массива символов.

2\. Это свойство не используется для компонент типа ksTItSpecialSymbol и ksTItFontSymbol из перечисления [ksTextItemEnum](kstextitemenum.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |