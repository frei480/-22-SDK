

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Аннотационные объекты ](ann_objects_fncts_common.md) ksAnnParEllipseArc - Создать объект "Аннотационная дуга эллипса" | Scroll [ [ [ ](ksannpoint.md "К следующему разделу")](ann_objects_fncts_common.md "На уровень выше")](ksannellipsearc.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksAnnParEllipseArc](ksdocument2d_ksannparellipsearc.md).

Синтаксис:

reference LIB_FUNC ksAnnParEllipseArc ( EllipseArcParam1 * par,

unsigned char term1,

unsigned char term2 );

Входные параметры:

| par | \- указатель на структуру параметров дуги эллипса [EllipseArcParam1](structellipsearcparam1.md), |
| --- | --- |
| term1, term2 | \- [типы значков](marktypes.md) на концах ломаной. |
  
Возвращаемое значение:

| указатель на аннотационную дугу эллипса | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Аннотационные объекты можно создавать только в составе макро. Допускается создание аннотационных объектов во временной группе для последующего добавления в макро.

2\. При разрушении макро аннотационные объекты превращаются в геометрические.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |