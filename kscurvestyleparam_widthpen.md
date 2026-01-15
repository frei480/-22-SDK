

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров стилей объектов ](cf1711377.md) > [Стиль линии ](cf1753270.md) > [Стиль линии (Интерфейс ksCurveStyleParam) ](kscurvestyleparam.md) > [ksCurveStyleParam - свойства ](kscurvestyleparam_props.md) widthPen - Способ задания толщины линии | Scroll [ [ [ ](kscurvestyleparam_methods.md "К следующему разделу")](kscurvestyleparam_props.md "На уровень выше")](kscurvestyleparam_screenwidth.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscurvestyleparam.md)

Тип данных:short.

Значения свойства:

| 0 | \- толщина задается пользователем, |
| --- | --- |
| 1 | \- толщина как у основной линии, |
| 2 | \- толщина как у тонкой линии, |
| 3 | \- толщина как у утолщенной линии. |
  
Синтаксис Automation:

| widthPen = iCurveStyleParam. widthPen | Получить свойство ([* ](1.md)) |
| --- | --- |
| iCurveStyleParam. widthPen = widthPen | Установить свойство ([* ](1.md)) |
| widthPen = iCurveStyleParam.GetWidthPen () | Получить свойство ([**](2.md)) |
| iCurveStyleParam.SetWidthPen( widthPen ) | Установить свойство ([**](2.md)) |
  
Примечание:

Если выбрано задание толщины пользователем, то используются значения толщины линии, заданные свойствами [paperWidth](kscurvestyleparam_paperwidth.md) и [screenWidth](kscurvestyleparam_screenwidth.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |