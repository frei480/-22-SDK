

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления пересечений ](intrsec_fncts_common.md) IntersectArcArc - Получить координаты точек пересечения двух дуг окружностей | Scroll [ [ [ ](intersectarcline.md "К следующему разделу")](intrsec_fncts_common.md "На уровень выше")](intrsec_fncts_common.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](intersectarcarc_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksIntersectArcArc](ksmathematic2d_ksintersectarcarc.md).

Синтаксис:

void IntersectArcArc (double xac, double yac,

double rada,

double fa1, double fa2,

short directa,

double xbc, double ybc,

double radb,

double fb1, double fb2,

short directb,

int * kp,

double xp[], double yp[]);

Входные параметры:

| xac, yac | \- координаты центра первой дуги, |
| --- | --- |
| rada | \- радиус первой дуги, |
| fa1, fa2 | \- углы начальной и конечной точек первой дуги, |
| directa | \- направление первой дуги: 1 - против часовой стрелки, -1 – по часовой стрелке, |
| xbc, ybc | \- координаты центра второй дуги, |
| radb | \- радиус второй дуги, |
| fb1, fb2 | \- углы начальной и конечной точек второй дуги, |
| directb | \- направление второй дуги: 1 - против часовой стрелки, -1 – по часовой стрелке. |
  
Выходные параметры:

| kp | \- число пересечений (от 0 до 2), |
| --- | --- |
| xp[], yp[] | \- массивы координат точки пересечения. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |