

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Элементы обозначений ](bb2348381.md) > [Интерфейс IDimensionText ](idimensiontext.md) > [IDimensionText - свойства ](idimensiontext_props.md) Sign - Номер условного значка перед номиналом | Scroll [ [ [ ](idimensiontext_signfont.md "К следующему разделу")](idimensiontext_props.md "На уровень выше")](idimensiontext_rectangle.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idimensiontext.md)

Тип данных: long

Значения свойства:

| 0 | \- нет значка, |
| --- | --- |
| 1 | \- диаметр, |
| 2 | \- квадрат, |
| 3 | \- К - радиус, |
| 4 | \- М - метрическая резьба, |
| >4 | \- символ из любого шрифта, задаваемого через свойство [IDimensionText::SignFont](idimensiontext_signfont.md) (по умолчанию 'Symbol type A'). |
  
Синтаксис Automation:

| Sign = Object.Sign | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.Sign = Sign | Установить свойство ([* ](1.md)) |
| Sign = Object.GetSign() | Получить свойство ([**](2.md)) |
| Object.SetSign( Sign ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Sign( &Sign ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.put_Sign( Sign ) | Установить свойство ([* ](1.md)) |
  
Примечание:

Позволяет получить установить номер условного значка перед номиналом.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |