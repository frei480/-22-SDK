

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления пересечений ](intrsec_fncts_common.md) IntersectCirCir - Получить координаты точек пересечения двух окружностей | Scroll [ [ [ ](intersectcirlin.md "К следующему разделу")](intrsec_fncts_common.md "На уровень выше")](intersectcirarc.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](intersectcircir_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksIntersectCirCir](ksmathematic2d_ksintersectcircir.md).

Синтаксис:

void IntersectCirCir (double xc1,double yc1,

double rad1, double xc2,

double yc2, double rad2,

int *kp, double xp, double yp);

Входные параметры:

| xc1, yc1 | \- координаты центра первой окружности, |
| --- | --- |
| rad1 | \- радиус первой окружности, |
| xc2, yc2 | \- координаты центра второй окружности, |
| rad2 | \- радиус второй окружности, |
  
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