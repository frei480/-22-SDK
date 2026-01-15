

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Аннотационные объекты ](ann_objects_fncts_common.md) AnnLineSeg - Построить аннотационный отрезок | Scroll [ [ [ ](ksanncircle.md "К следующему разделу")](ann_objects_fncts_common.md "На уровень выше")](annarcbypoint.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](annlineseg_annarcbypoint_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksAnnLineSeg](ksdocument2d_ksannlineseg.md).

Синтаксис:

reference AnnLineSeg (double x1, double y1,

double x2, double y2,

unsigned char term1, unsigned char term2,

unsigned short style);

Входные параметры:

| x1, y1 | \- координаты первой точки отрезка, |
| --- | --- |
| x2, y2 | \- координаты второй точки отрезка, |
| term1, term2 | \- [типы значков](marktypes.md) на концах линии, |
| style | \- [стиль линии](lstyles.md). |
  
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