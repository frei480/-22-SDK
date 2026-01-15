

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Математические функции ](math_fncts_common.md) ksPointFromMtr - Пересчитать координаты точки из локальной СК в СК вида | Scroll [ [ [ ](kspointintomtr.md "К следующему разделу")](math_fncts_common.md "На уровень выше")](ksmakeenclosecontours.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kspointfrommtr_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksPointFromMtr.](ksdocument2d_kspointfrommtr.md)

Синтаксис:

int ksPointFromMtr (double x, double y, double *xn, double *yn);

Входные параметры:

| x, y | \- координаты точки в локальной системе координат, |
| --- | --- |
  
Выходные параметры:

| xn, yn | \- координаты точки в СК вида. |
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