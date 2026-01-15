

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Математические функции ](math_fncts_common.md) ksGetCurvePerpendicular - Получить угол нормали к кривой в заданной точке | Scroll [ [ [ ](ksgetcurvepoint.md "К следующему разделу")](math_fncts_common.md "На уровень выше")](ksgetcurveminmaxparametr.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetcurveperpendicular_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksGetCurvePerpendicular](ksmathematic2d_ksgetcurveperpendicular.md).

Синтаксис:

double ksGetCurvePerpendicular (reference curve, double x, double y);

Входные параметры:

| curve | \- указатель на кривую, |
| --- | --- |
| x, y | \- координаты точки. |
  
Возвращаемое значение:

| угол нормали к кривой в заданной точке (в градусах). | \- в случае успеха, |
| --- | --- |
| -1 | \- в случае неудачи. |
  
Примечание:

Если указанная точка не находится на кривой, она проецируется на кривую.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |