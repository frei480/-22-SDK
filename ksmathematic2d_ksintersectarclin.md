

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейс математических функций (Интерфейс ksMathematic2D) ](ksmathematic2d.md) > [ksMathematic2D - методы ](ksmathematic2d_methods.md) ksIntersectArcLin - Получить координаты точек пересечения дуги окружности и прямой | Scroll [ [ [ ](ksmathematic2d_ksintersectcirarc.md "К следующему разделу")](ksmathematic2d_methods.md "На уровень выше")](ksmathematic2d_ksintersectarcarc.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmathematic2d.md)

Аналог данного метода при использовании API экспортных функций - [IntersectArcLine](intersectarcline.md).

Синтаксис Automation:

BOOL ksIntersectArcLin (double xc,

double yc,

double rad,

double f1,

double f2,

long n,

double x,

double y,

double ang,

LPDISPATCH param);

Входные параметры:

| xc, yc | \- координаты центра окружности, |
| --- | --- |
| rad | \- радиус окружности, |
| f1, f2 | \- углы начальной и конечной точек дуги, |
| n | \- направление дуги: 1 - против часовой стрелки, -1 - по часовой стрелке, |
| x, y | \- координаты точки на прямой, |
| ang | \- угол наклона прямой. |
  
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