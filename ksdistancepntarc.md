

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления длин, расстояний, углов и МЦХ ](measures_fncts_common.md) ksDistancePntArc - Получить расстояние между точкой и дугой | Scroll [ [ [ ](ksdistancepntcircle.md "К следующему разделу")](measures_fncts_common.md "На уровень выше")](kscalcmassinertiaproperties.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksdistancepntlineseg_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksDistancePntArc](ksmathematic2d_ksdistancepntarc.md).

Синтаксис:

double ksDistancePntArc (double x, double y,

double xac, double yac,

double rada,

double fa1, double fa2,

short directa);

Входные параметры:

| x, y | \- координаты точки, |
| --- | --- |
| xac, yac | \- координаты центра дуги, |
| rada | \- радиус дуги, |
| fa1, fa2 | \- начальный и конечный углы дуги, |
| directa | \- направление дуги: 1 - против часовой стрелки, -1 – по часовой стрелке. |
  
Возвращаемое значение:

| расстояние между точкой и дугой. | \- в случае успеха, |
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