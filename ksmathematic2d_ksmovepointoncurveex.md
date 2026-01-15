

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейс математических функций (Интерфейс ksMathematic2D) ](ksmathematic2d.md) > [ksMathematic2D - методы ](ksmathematic2d_methods.md) ksMovePointOnCurveEx - Переместить точку на расстояние len по кривой | Scroll [ [ [ ](ksmathematic2d_ksgetcurveperpendicularbyt.md "К следующему разделу")](ksmathematic2d_methods.md "На уровень выше")](ksmathematic2d_kslinepointtangentcurve.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmathematic2d.md)

Аналог данного метода при использовании API экспортных функций - [ksMovePointOnCurveEx](ksmovepointoncurveex.md).

Синтаксис Automation:

BOOL ksMovePointOnCurveEx( long curve, double* x, double* y, double* t, double len, long dir, long ext );

Входные параметры:

| curve | \- указатель на кривую, |
| --- | --- |
| len | \- расстояние, на которое нужно сместить точку, |
| dir | \- направление продвижения точки: 1 - в направлении построения кривой -1 - в обратном направлении, |
| ext | \- учитывать продолжение кривой. |
  
Выходной параметр:

| x, y | \- координаты точки. |
| --- | --- |
| t | \- параметр кривой. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

•Если в функцию перелается указатель на параметр кривой t, он используется в качестве начального параметра кривой для сдвига.

•Если указатель не передается, начальный параметр кривой определяется по координатам x, y.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |