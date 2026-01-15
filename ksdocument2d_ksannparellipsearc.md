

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Аннотационные объекты ](bt1730611.md) ksAnnParEllipseArc - Создать объект "Аннотационная дуга эллипса" | Scroll [ [ [ ](ksdocument2d_ksannpoint.md "К следующему разделу")](bt1730611.md "На уровень выше")](ksdocument2d_ksannlineseg.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksAnnParEllipseArc](ksannparellipsearc.md).

Синтаксис Automation:

long LIB_FUNC ksAnnParEllipseArc( LPDISPATCH par,

short term1,

short term2 );

Входные параметры:

| par | \- указатель на интерфейс параметров параметров дуги эллипса [ksEllipseArcParam1](ksellipsearcparam1.md), |
| --- | --- |
| term1, term2 | \- [типы значков](marktypes.md) на концах ломаной. |
  
Возвращаемое значение:

| указатель на аннотационную дугу эллипса | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Аннотационные объекты можно создавать только в составе макро. Допускается создание аннотационных объектов во временной группе для последующего добавления в макро.

2\. При разрушении макро-аннотационные объекты превращаются в геометрические.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |