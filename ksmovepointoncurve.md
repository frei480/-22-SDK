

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


| [API экспортных функций](export_function.md) > [Редактирование графических объектов ](cn1712096.md) > [Функции редактирования объектов чертежа ](draft_edit_fncts_common.md) ksMovePointOnCurve - Получить координаты точки, находящейся на указанном расстоянии вдоль кривой от указанной точки | Scroll [ [ [ ](ksmovepointoncurveex.md "К следующему разделу")](draft_edit_fncts_common.md "На уровень выше")](ksgetsnapinfo.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksmovepointoncurve_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksMovePointOnCurve](ksmathematic2d_ksmovepointoncurve.md).

Синтаксис:

int ksMovePointOnCurve (reference curve,

double * x, double * y,

double len,

int dir);

Входные параметры:

| curve | \- указатель на кривую, |
| --- | --- |
| len | \- расстояние, на которое нужно сместить точку, |
| dir | \- направление продвижения точки: 1 - в направлении построения кривой, -1 - в обратном направлении. |
  
Выходные параметры:

| x, y | \- координаты точки. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Если точка не находится на кривой, она проецируется на кривую.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |