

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) > [Интерфейс IArcDimension ](iarcdimension.md) > [IArcDimension - свойства ](iarcdimension_props.md) TextPointer - Указатель от текста к дуге | Scroll [ [ [ ](iarcdimension_xc.md "К следующему разделу")](iarcdimension_props.md "На уровень выше")](iarcdimension_shelfy.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iarcdimension.md)

Тип данных: BOOL

Значения свойства:

| true | \- отрисовать указатель; |
| --- | --- |
| false | \- не отрисовывать указатель. |
  
Синтаксис Automation:

| TextPointer = Object.TextPointer | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.TextPointer = TextPointer | Установить свойство ([* ](1.md)) |
| TextPointer = Object.GetTextPointer() | Получить свойство ([**](2.md)) |
| Object.SetTextPointer( TextPointer ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_TextPointer( &TextPointer ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.put_TextPointer( TextPointer ) | Установить свойство ([* ](1.md)) |
  
Примечание:

Свойство позволяет включить соединить указателем дугу и текст, относящегося к ней размера. Это может потребоваться, например, при простановке размеров концентрических дуг с одинаковым раствором и начальным углом.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |