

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейс математических функций (Интерфейс ksMathematic2D) ](ksmathematic2d.md) > [ksMathematic2D - методы ](ksmathematic2d_methods.md) ksIntersectLinSCir - Получить координаты точек пересечения отрезка и окружности | Scroll [ [ [ ](ksmathematic2d_ksintersectlinsline.md "К следующему разделу")](ksmathematic2d_methods.md "На уровень выше")](ksmathematic2d_ksintersectlinsarc.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmathematic2d.md)

Аналог данного метода при использовании API экспортных функций - [IntersectLinSCir](intersectlinscir.md).

Синтаксис Automation:

BOOL ksIntersectLinSCir (double x1,

double y1,

double x2,

double y2,

double xc,

double yc,

double rad,

LPDISPATCH param);

Входные параметры:

| x1, y1 | \- координаты начальной точки отрезка, |
| --- | --- |
| x2, y2 | \- координаты конечной точки отрезка, |
| xc, yc | \- координаты центра окружности, |
| rad | \- радиус окружности. |
  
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