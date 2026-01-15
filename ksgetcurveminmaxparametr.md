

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Математические функции ](math_fncts_common.md) ksGetCurveMinMaxParametr - Получить минимальный и максимальный параметр кривой | Scroll [ [ [ ](ksgetcurveperpendicular.md "К следующему разделу")](math_fncts_common.md "На уровень выше")](ksequalpoints.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksGetCurveMinMaxParametr](ksmathematic2d_ksgetcurveminmaxparametr.md).

Синтаксис:

int ksGetCurveMinMaxParametr (reference curve,double *tMin,double *tMax);

Входные параметры:

| curve | \- указатель на кривую, |
| --- | --- |
  
Выходные параметры:

| tMin | \- минимальный параметр кривой, |
| --- | --- |
| tMax | \- максимальный параметр кривой. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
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