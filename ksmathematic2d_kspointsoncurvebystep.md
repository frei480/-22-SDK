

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейс математических функций (Интерфейс ksMathematic2D) ](ksmathematic2d.md) > [ksMathematic2D - методы ](ksmathematic2d_methods.md) ksPointsOnCurveByStep - Получить массив точек, расположенных на кривой с заданным шагом | Scroll [ [ [ ](ksmathematic2d_ksrotate.md "К следующему разделу")](ksmathematic2d_methods.md "На уровень выше")](ksmathematic2d_kspointsoncurve.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmathematic2d.md)

Аналог данного метода при использовании API экспортных функций - [ksPointsOnCurveByStep](kspointsoncurvebystep.md).

Синтаксис Automation:

LPDISPATCH ksPointsOnCurveByStep (long curve,

double step);

Входные параметры:

| curve | \- указатель на кривую, |
| --- | --- |
| step | \- шаг точек вдоль кривой. |
  
Возвращаемое значение:

|  | \- указатель на динамический массив математических точек [ksDynamicArray](ksdynamicarray.md) типа POINT_ARR. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |