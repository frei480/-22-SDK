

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Аннотационные объекты ](ann_objects_fncts_common.md) AnnArcByPoint - Создать аннотационную дугу по точкам | Scroll [ [ [ ](annlineseg.md "К следующему разделу")](ann_objects_fncts_common.md "На уровень выше")](ann_objects_fncts_common.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](annlineseg_annarcbypoint_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksAnnArcByPoint](ksdocument2d_ksannarcbypoint.md).

Синтаксис:

reference AnnArcByPoint (double xc, double yc, double rad,

double x2, double y2,

short direction,

unsigned char term1, unsigned char term2,

unsigned short style);

Входные параметры:

| xc, yc | \- координаты центра дуги, |
| --- | --- |
| rad | \- радиус дуги, |
| x1, y1 | \- координаты начальной точки дуги, |
| x2, y2 | \- координаты конечной точки дуги, |
| direction | \- направление отрисовки дуги: 1 - против часовой стрелки, -1 - по часовой стрелке, |
| term1, term2 | \- [типы значков](marktypes.md) на концах дуги, |
| style | \- [стиль линии](lstyles.md). |
  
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