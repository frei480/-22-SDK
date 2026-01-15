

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров размеров ](cf1713887.md) > [Линейные и угловые размеры ](cf1715343.md) > [Отрисовка линейных и угловых размеров (Интерфейс ksDimDrawingParam) ](ksdimdrawingparam.md) > [ksDimDrawingParam - свойства ](ksdimdrawingparam_props.md) textBase - Параметр отрисовки текста | Scroll [ [ [ ](ksdimdrawingparam_methods.md "К следующему разделу")](ksdimdrawingparam_props.md "На уровень выше")](ksdimdrawingparam_textpos.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdimdrawingparam.md)

Тип данных: short.

Значения свойства:

| 0 | \- в центре, |
| --- | --- |
| 1 | \- на расстояние (или угол) [textPos](ksdimdrawingparam_textpos.md) относительно первой точки, |
| 2 | \- на расстояние (или угол) textPos относительно второй точки, |
| 3 | \- общая размерная линия, |
| 4 | \- первый размер в цепочке размерных линий. |
  
Синтаксис Automation:

| textBase = iDimDrawing.textBase | Получить свойство ([* ](1.md)) |
| --- | --- |
| iDimDrawing.textBase = textBase | Установить свойство ([* ](1.md)) |
| textBase = iDimDrawing.GetTextBase() | Получить свойство ([**](2.md)) |
| iDimDrawing.SetTextBase( textBase ) | Установить свойство ([**](2.md)) |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |