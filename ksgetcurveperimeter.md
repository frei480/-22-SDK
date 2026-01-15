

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления длин, расстояний, углов и МЦХ ](measures_fncts_common.md) ksGetCurvePerimeter - Получить длину периметра кривой | Scroll [ [ [ ](ksviewgetdensity.md "К следующему разделу")](measures_fncts_common.md "На уровень выше")](ksdistancepntpntoncurve.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetcurveperimeter_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksGetCurvePerimeter](ksmathematic2d_ksgetcurveperimeter.md).

Синтаксис:

double ksGetCurvePerimeter (reference curve,

unsigned char dimension);

Входные параметры:

| curve | \- указатель на кривую, |
| --- | --- |
| dimension | \- размерность длины. |
  
[Размерности длины...](lentypes.md)

Возвращаемое значение:

| длина периметра кривой | \- в случае успеха, |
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