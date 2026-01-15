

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления длин, расстояний, углов и МЦХ ](measures_fncts_common.md) ksDistancePntCircle - Получить расстояние между точкой и окружностью | Scroll [ [ [ ](ksdistancepntline.md "К следующему разделу")](measures_fncts_common.md "На уровень выше")](ksdistancepntarc.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksdistancepntlineseg_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksDistancePntCircle](ksmathematic2d_ksdistancepntcircle.md).

Синтаксис:

double ksDistancePntCircle (double x,

double y,

double xc, double yc,

double rad);

Входные параметры:

| x, y | \- координаты точки, |
| --- | --- |
| xc, yc | \- координаты центра окружности, |
| rad | \- радиус окружности. |
  
Возвращаемое значение:

| расстояние между точкой и окружностью. | \- в случае успеха, |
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