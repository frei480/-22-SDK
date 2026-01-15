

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейс математических функций (Интерфейс ksMathematic2D) ](ksmathematic2d.md) > [ksMathematic2D - методы ](ksmathematic2d_methods.md) ksDistancePntPntOnCurve - Получить расстояние между двумя точками на кривой | Scroll [ [ [ ](ksmathematic2d_ksdistancet1t2oncurve.md "К следующему разделу")](ksmathematic2d_methods.md "На уровень выше")](ksmathematic2d_ksdistancepntpnt.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmathematic2d.md)

Аналог данного метода при использовании API экспортных функций - [ksDistancePntPntOnCurve](ksdistancepntpntoncurve.md).

Синтаксис Automation:

double ksDistancePntPntOnCurve (long curve,

double x1,

double y1,

double x2,

double y2);

Входные параметры:

| curve | \- указатель на кривую, |
| --- | --- |
| x1, y1 | \- координаты первой точки, |
| x2, y2 | \- координаты второй точки. |
  
Возвращаемое значение:

| расстояние между двумя точками на кривой | \- в случае успеха, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Если заданные точки не находятся на кривой, то определяется расстояние между их проекциями на кривую.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |