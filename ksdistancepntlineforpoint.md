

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления длин, расстояний, углов и МЦХ ](measures_fncts_common.md) ksDistancePntLineForPoint - Получить расстояние между точкой и прямой, заданной двумя точками | Scroll [ [ [ ](ksdistancepntlineseg.md "К следующему разделу")](measures_fncts_common.md "На уровень выше")](ksdistancepntline.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksdistancepntlineforpoint_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksDistancePntLineForPoint](ksmathematic2d_ksdistancepntlineforpoint.md).

Синтаксис:

double ksDistancePntLineForPoint (double x,

double y,

double x1,

double y1,

double x2,

double y2);

Входные параметры:

| x, y | \- координаты точки, |
| --- | --- |
| x1, y1 | \- координаты первой точки на прямой, |
| x2, y2 | \- координаты второй точки на прямой. |
  
Возвращаемое значение:

| расстояние между точкой и прямой. | \- в случае успеха, |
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