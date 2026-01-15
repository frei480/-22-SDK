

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления пересечений ](intrsec_fncts_common.md) IntersectArcLine - Получить координаты точек пересечения дуги окружности и прямой | Scroll [ [ [ ](intersectcirarc.md "К следующему разделу")](intrsec_fncts_common.md "На уровень выше")](intersectarcarc.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](intersectarcline_example.md)

Синтаксис:

void IntersectArcLine (double xc,

double yc,

double rad,

double f1,

double f2,

int n,

double x,

double y,

double ang,

int *kp,

double xp[],

double yp[]);

Входные параметры:

| xc, yc | \- координаты центра окружности, |
| --- | --- |
| rad | \- радиус дуги, |
| f1, f2 | \- углы начальной и конечной точек дуги, |
| n | \- направление дуги, |
| x, y | \- координаты точки на прямой, |
| ang | \- угол наклона прямой. |
  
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