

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления длин, расстояний, углов и МЦХ ](measures_fncts_common.md) ksDistancePntLine - Получить расстояние между точкой и прямой, заданной точкой и углом | Scroll [ [ [ ](ksdistancepntlineforpoint.md "К следующему разделу")](measures_fncts_common.md "На уровень выше")](ksdistancepntcircle.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksdistancepntlineseg_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksDistancePntLine](ksmathematic2d_ksdistancepntline.md).

Синтаксис:

double ksDistancePntLine (double x,

double y,

double x1,

double y1,

double angle);

Входные параметры:

| x, y | \- координаты точки, |
| --- | --- |
| x1, y1 | \- координаты точки на прямой, |
| angle | \- угол наклона прямой. |
  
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