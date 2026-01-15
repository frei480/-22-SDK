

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Аннотационные объекты ](bt1730611.md) ksAnnLineSeg - Создать аннотационный отрезок | Scroll [ [ [ ](ksdocument2d_ksannparellipsearc.md "К следующему разделу")](bt1730611.md "На уровень выше")](ksdocument2d_ksannellipsearc.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [AnnLineSeg](annlineseg.md).

Синтаксис Automation:

long ksAnnLineSeg (double x1,

double y1,

double x2,

double y2,

short term1,

short term2,

long style);

Входные параметры:

| x1, y1 | \- координаты первой точки отрезка, |
| --- | --- |
| x2, y2 | \- координаты второй точки отрезка, |
| term1, term2 | \- типы значков на концах линии, |
| style | \- стиль линии. |
  
[Системные типы значков...](marktypes.md)

[Системные стили линий...](lstyles.md)

Возвращаемое значение:

| указатель на аннотационный отрезок | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |