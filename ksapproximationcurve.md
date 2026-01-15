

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


| [API экспортных функций](export_function.md) > [Редактирование графических объектов ](cn1712096.md) > [Функции редактирования объектов чертежа ](draft_edit_fncts_common.md) ksApproximationCurve - Аппроксимировать кривую дугами | Scroll [ [ [ ](kscalcrasterscale.md "К следующему разделу")](draft_edit_fncts_common.md "На уровень выше")](getobjparam.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksapproximationcurve_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksApproximationCurve](ksdocument2d_ksapproximationcurve.md).

Синтаксис:

reference ksApproximationCurve (reference p,

double eps,

unsigned char curentLayer,

double maxRad,

unsigned char smooth);

Входные параметры:

| p | \- указатель на аппроксимируемую кривую, |
| --- | --- |
| eps | \- точность аппроксимации (от 1e-7 до 1) |
| curentLayer | \- тип размещения получившихся объектов на слоях: 0 - на слой кривой, 1 - в текущий слой, |
| maxRad | \- максимально допустимый радиус дуг, (0 - ограничение не накладывается), |
| smooth | \- признак сопряжения: 1 - гладкое, 0 - не гладкое. |
  
Возвращаемое значение:

| указатель на контур, дугу, отрезок | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Аппроксимируются кривые Безье, NURBS, эквидистанты, эллипсы, дуги эллипсов и контуры. Остальные кривые игнорируются.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |