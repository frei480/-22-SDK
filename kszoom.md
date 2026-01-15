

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции управления масштабом ](zoom_fncts_common.md) ksZoom - Задать масштаб изображения прямоугольной рамкой | Scroll [ [ [ ](kszoomprevnextorall.md "К следующему разделу")](zoom_fncts_common.md "На уровень выше")](ksrefreshactivewindow.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kszoom_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksZoom](ksdocument2d_kszoom.md).

Синтаксис:

int ksZoom (double x1, double y1, double x2, double y2);

Входные параметры:

| x1, y1 | \- координаты (в СК вида) первой точки диагонали рамки, |
| --- | --- |
| x2, y2 | \- координаты (в СК вида) второй точки диагонали рамки. |
  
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