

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Аннотационные объекты ](bt1730611.md) ksAnnArcByPoint - Создать аннотационную дугу по точкам | Scroll [ [ [ ](ksdocument2d_ksanncircle.md "К следующему разделу")](bt1730611.md "На уровень выше")](bt1730611.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [AnnArcByPoint](annarcbypoint.md).

Синтаксис Automation:

long ksAnnArcByPoint (double xc,

double yc,

double rad,

double x1,

double y1,

double x2,

double y2,

short direction,

short term1,

short term2,

long style);

Входные параметры:

| xc, yc | \- координаты центра дуги, |
| --- | --- |
| rad | \- радиус дуги, |
| x1, y1 | \- координаты начальной точки дуги, |
| x2, y2 | \- координаты конечной точки дуги, |
| direction | \- направление отрисовки дуги: 1 - против часовой стрелки, -1 - по часовой стрелке, |
| term1, term2 | типы значков на концах дуги, |
| style | стиль линии. |
  
[Системные типы значков...](marktypes.md)

[Системные стили линий...](lstyles.md)

Возвращаемое значение:

| указатель на аннотационную дугу | \- в случае удачного завершения, |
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