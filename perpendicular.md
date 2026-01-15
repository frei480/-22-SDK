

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления пересечений ](intrsec_fncts_common.md) Perpendicular - Получить координаты точки пересечения отрезка и перпендикуляра к нему, проходящего через заданную точку | Scroll [ [ [ ](tan_couple_fncts_common.md "К следующему разделу")](intrsec_fncts_common.md "На уровень выше")](ksintersectcurvcurvex.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](perpendicular_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksPerpendicular](ksmathematic2d_ksperpendicular.md).

Синтаксис:

void Perpendicular (double x, double y, double x1, double y1,

double x2, double y2, double *xp, double *yp);

Входные параметры:

| x, y | \- координаты точки, |
| --- | --- |
| x1, y1 | \- координаты начальной точки отрезка, |
| x2, y2 | \- координаты конечной точки отрезка. |
  
Выходные параметры:

| xp, yp | \- координаты точки пересечения отрезка и перпендикуляра к нему, проходящего через заданную точку. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |