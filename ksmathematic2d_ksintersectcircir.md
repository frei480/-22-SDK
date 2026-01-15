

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейс математических функций (Интерфейс ksMathematic2D) ](ksmathematic2d.md) > [ksMathematic2D - методы ](ksmathematic2d_methods.md) ksIntersectCirCir - Получить координаты точек пересечения двух окружностей | Scroll [ [ [ ](ksmathematic2d_ksintersectcirlin.md "К следующему разделу")](ksmathematic2d_methods.md "На уровень выше")](ksmathematic2d_ksintersectcirarc.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmathematic2d.md)

Аналог данного метода при использовании API экспортных функций - [IntersectCirCir](intersectcircir.md).

Синтаксис Automation:

BOOL ksIntersectCirCir (double xc1,

double yc1,

double radius1,

double xc2,

double yc2,

double radius2,

LPDISPATCH param);

Входные параметры:

| xc1, yc1 | \- координаты центра первой окружности, |
| --- | --- |
| radius1 | \- радиус первой окружности, |
| xc2, yc2 | \- координаты центра второй окружности, |
| radius2 | \- радиус второй окружности, |
  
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