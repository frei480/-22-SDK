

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления пересечений ](intrsec_fncts_common.md) IntersectCirLin - Получить координаты точек пересечения окружности и прямой | Scroll [ [ [ ](intersectcurvcurv.md "К следующему разделу")](intrsec_fncts_common.md "На уровень выше")](intersectcircir.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](intersectcirlin_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksIntersectCirLin](ksmathematic2d_ksintersectcirlin.md).

Синтаксис:

void IntersectCirLin (double xc,

double yc,

double rad,

double x,

double y,

double ang,

int *kp,

double xp,

double yp);

Входные параметры:

| xc, yc | \- координаты центра окружности, |
| --- | --- |
| rad | \- радиус окружности, |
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