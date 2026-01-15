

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Математические функции ](math_fncts_common.md) Rotate - Повернуть точку относительно центра | Scroll [ [ [ ](sheettoview.md "К следующему разделу")](math_fncts_common.md "На уровень выше")](movepoint.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](rotate_example.md)

Аналог данной функции при использовании Automation - метод [ksMathematic2D::ksRotate](ksmathematic2d_ksrotate.md).

Синтаксис:

void Rotate (double x, double y, double xc, double yc, double ang, double *xr, double *yr);

Входные параметры:

| x, y | \- координаты базовой точки, |
| --- | --- |
| xс, yс | \- координаты центра поворота, |
| ang | \- угол поворота. |
  
Выходные параметры:

| xr, yr | \- координаты точки после поворота. |
| --- | --- |
  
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