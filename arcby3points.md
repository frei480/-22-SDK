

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Графические примитивы ](gr_primits_fncts_common.md) ArcBy3Points - Создать дугу окружности по трем точкам | Scroll [ [ [ ](arcbypoint.md "К следующему разделу")](gr_primits_fncts_common.md "На уровень выше")](arcbyangle.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](arc_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksArcBy3Points.](ksdocument2d_ksarcby3points.md)

Синтаксис:

reference ArcBy3Points (double x1,

double y1,

double x2,

double y2,

double x3,

double y3,

int style);

Входные параметры:

| x1, y1 | \- координаты начальной точки на дуге, |
| --- | --- |
| x2, y2 | \- координаты средней точки на дуге, |
| x3, y3 | \- координаты конечной точки на дуге, |
| style | \- [стиль линии](lstyles.md). |
  
Возвращаемое значение:

| указатель на дугу | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Объект создается в текущем слое текущего вида.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |