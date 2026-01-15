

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров размеров ](cf1713887.md) > [Размерная надпись (Интерфейс ksDimTextParam) ](ksdimtextparam.md) > [ksDimTextParam - свойства ](ksdimtextparam_props.md) sign - Тип условного значка перед номиналом размера | Scroll [ [ [ ](ksdimtextparam_stringflag.md "К следующему разделу")](ksdimtextparam_props.md "На уровень выше")](ksdimtextparam_bitflag.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdimtextparam.md)

Тип данных:long.

Значения свойства:

| 0 | \- нет значка, |
| --- | --- |
| 1 | \- диаметр, |
| 2 | \- квадрат, |
| 3 | \- радиус, |
| >3 | \- номер значка из шрифта "Symbol type A", |
| 4 | \- М - метрическая резьба, |
| 210 | \- символ сферы. |
  
Синтаксис Automation:

| sign = iDimText.sign | Получить свойство ([* ](1.md)) |
| --- | --- |
| iDimText.sign = sign | Установить свойство ([* ](1.md)) |
| sign = iDimText.GetSign() | Получить свойство ([**](2.md)) |
| iDimText.SetSign( sign ) | Установить свойство ([**](2.md)) |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |