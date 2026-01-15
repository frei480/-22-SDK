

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейс математических функций (Интерфейс ksMathematic2D) ](ksmathematic2d.md) > [ksMathematic2D - методы ](ksmathematic2d_methods.md) ksIntersectArcArc - Получить координаты точек пересечения двух дуг окружностей | Scroll [ [ [ ](ksmathematic2d_ksintersectarclin.md "К следующему разделу")](ksmathematic2d_methods.md "На уровень выше")](ksmathematic2d_ksgetcurveperpendicularbyt.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmathematic2d.md)

Аналог данного метода при использовании API экспортных функций - [IntersectArcArc](intersectarcarc.md).

Синтаксис Automation:

BOOL ksIntersectArcArc (double xac,

double yac,

double rada,

double fa1,

double fa2,

short directa,

double xbc,

double ybc,

double radb,

double fb1,

double fb2,

short directb,

LPDISPATCH param);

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
  
Выходной параметр:

| param | \- указатель на интерфейс динамического массива параметров математической точки типа POINT_ARR [ksDynamicArray](ksdynamicarray.md). |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- пересечение данных объектов обнаружено, |
| --- | --- |
| FALSE | \- пересечение не обнаружено. |
  
Смотрите также: [ksMathPointParam](ksmathpointparam.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |