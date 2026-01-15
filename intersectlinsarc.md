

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления пересечений ](intrsec_fncts_common.md) IntersectLinSArc - Получить координаты точек пересечения отрезка и дуги | Scroll [ [ [ ](intersectlinscir.md "К следующему разделу")](intrsec_fncts_common.md "На уровень выше")](intersectlinlin.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](intersectlinsarc_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksIntersectLinSArc](ksmathematic2d_ksintersectlinsarc.md).

Синтаксис:

void IntersectLinSArc (double x1, double y1,

double x2, double y2,

double xc, double yc,

double rad,

double f1, double f2,

short direct,

int * kp,

double xp, double yp);

Входные параметры:

| x1, y1 | \- координаты начальной точки отрезка, |
| --- | --- |
| x2, y2 | \- координаты конечной точки отрезка, |
| xc, yc | \- координаты центра дуги, |
| rad | \- радиус дуги, |
| f1, f2 | \- углы начальной и конечной точек дуги, |
| direct | \- направление дуги: \- 1 - против часовой стрелки, \- 1 - по часовой стрелке. |
  
Выходные параметры:

| kp | \- число пересечений (от 0 до 2), |
| --- | --- |
| xp, yp | \- координаты точки пересечения. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |