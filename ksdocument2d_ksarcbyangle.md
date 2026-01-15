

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Графические примитивы ](bt1730616.md) ksArcByAngle - Создать дугу по двум точкам и углу раствора | Scroll [ [ [ ](ksdocument2d_ksarcbypoint.md "К следующему разделу")](bt1730616.md "На уровень выше")](bt1730616.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ArcByAngle](arcbyangle.md).

Синтаксис Automation:

long ksArcByAngle (double xc,

double yc,

double rad,

double f1,

double f2,

short direction,

long style);

Входные параметры:

| xc, yc | \- координаты центра дуги, |
| --- | --- |
| rad | \- радиус дуги, |
| f1, f2 | \- начальный и конечный угол дуги в градусах, |
| direction | \- направление отрисовки дуги: 1 - против часовой стрелки, -1 - по часовой стрелке, |
| style | \- стиль линии. |
  
[Системные стили линий...](lstyles.md)

Возвращаемое значение:

| указатель на дугу | \- в случае удачного завершения, |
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