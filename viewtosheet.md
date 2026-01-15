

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Математические функции ](math_fncts_common.md) ViewToSheet - Пересчитать координаты точки из СК текущего вида в СК листа | Scroll [ [ [ ](intrsec_fncts_common.md "К следующему разделу")](math_fncts_common.md "На уровень выше")](tand.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](getviewnumber_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksViewToSheet](ksdocument2d_ksviewtosheet.md).

Синтаксис:

int ViewToSheet (double x, double y, double * outX, double * outY);

Входные параметры:

| x, y | \- координаты точки в системе координат вида. |
| --- | --- |
  
Выходные параметры:

| outX, outY | \- координаты точки в системе координат листа. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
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