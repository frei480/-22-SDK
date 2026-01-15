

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления пересечений ](intrsec_fncts_common.md) IntersectLinSLinS - Получить координаты точки пересечения двух отрезков | Scroll [ [ [ ](ksintersectcurvcurv.md "К следующему разделу")](intrsec_fncts_common.md "На уровень выше")](intersectlinsline.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](intersectlinslins_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksIntersectLinSLinS](ksmathematic2d_ksintersectlinslins.md).

Синтаксис:

Void IntersectLinSLinS (double x11, double y11,

double x12, double y12,

double x21, double y21,

double x22, double y22,

int * kp,

double * xp, double *yp);

Входные параметры:

| x11, y11 | \- координаты начальной точки первого отрезка, |
| --- | --- |
| x12, y12 | \- координаты конечной точки первого отрезка, |
| x21, y21 | \- координаты начальной точки второго отрезка, |
| x22, y22 | \- координаты конечной точки второго отрезка. |
  
Выходные параметры:

| kp | \- число пересечений (0 или 1), |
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