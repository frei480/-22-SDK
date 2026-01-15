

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Кривые Безье, Nurbs, ломаные ](nurbs_fncts_common.md) NurbsForConicCurve - Создать NURBS по характеристическим точкам конического сечения | Scroll [ [ [ ](nurbspoint.md "К следующему разделу")](nurbs_fncts_common.md "На уровень выше")](nurbs.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](nurbsforconiccurve_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksNurbsForConicCurve](ksdocument2d_ksnurbsforconiccurve.md).

Синтаксис:

reference NurbsForConicCurve (double x[4],

double y[4],

unsigned short style);

Входные параметры:

| x[4], y[4] | \- массивы координат характеристических точек конического сечения; точки не должны совпадать, а касательные к кривой в этих точках не должны быть параллельными, |
| --- | --- |
| style | \- стиль линии. |
  
[Системные стили линий...](lstyles.md)

Возвращаемое значение:

| указатель на NURBS | \- в случае удачного завершения, |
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