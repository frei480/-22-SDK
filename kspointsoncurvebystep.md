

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Графические примитивы ](gr_primits_fncts_common.md) ksPointsOnCurveByStep - Получить массив точек, расположенных на кривой с заданным шагом | Scroll [ [ [ ](ksrectangle.md "К следующему разделу")](gr_primits_fncts_common.md "На уровень выше")](ksparellipsearc.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kspointsoncurvebystep_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksPointsOnCurveByStep](ksmathematic2d_kspointsoncurvebystep.md).

Синтаксис:

reference ksPointsOnCurveByStep (reference curve,

double step);

Входные параметры:

| curve | \- указатель на кривую, |
| --- | --- |
| step | \- шаг точек вдоль кривой. |
  
Возвращаемое значение:

| указатель на динамический массив математических точек [ksDynamicArray](ksdynamicarray.md) типа POINT_ARR. | \- в случае успеха, |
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