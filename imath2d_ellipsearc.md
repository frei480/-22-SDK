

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


| [API интерфейсов. Версия 7](applicate.md) > [2D математика ](mathematick.md) > [Интерфейс IMath2D ](imath2d.md) > [IMath2D - методы ](imath2d_methods.md) EllipseArc - Временная математическая дуга эллипса | Scroll [ [ [ ](imath2d_line.md "К следующему разделу")](imath2d_methods.md "На уровень выше")](imath2d_ellipse.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imath2d.md)

Синтаксис Automation:

LPDISPATCH EllipseArc( double Xc,

double Yc,

double A,

double B,

double Angle,

double Angle1,

double Angle2 );

Синтаксис COM:

HRESULT EllipseArc( double Xc,

double Yc,

double A,

double B,

double Angle,

double Angle1,

double Angle2,

ICurve2D ** Result );

Входные параметры:

| Xc, Yc | \- координаты центра дуги эллипса, |
| --- | --- |
| А, В | \- длина полуосей дуги эллипса, |
| Angle | \- угол наклона дуги эллипса к оси ОХ. |
| Angle1 | \- начальный угол дуги к оси А, |
| Angle2 | \- конечный угол дуги к оси А. |
  
Возвращаемое значение:

|  | \- указатель на интерфейс математической кривой [ICurve2D](icurve2d.md). |
| --- | --- |
  
Примечание:

Метод позволяет создать временную математическую дугу эллипса.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |