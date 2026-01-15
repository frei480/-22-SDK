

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


| [API интерфейсов. Версия 7](applicate.md) > [2D математика ](mathematick.md) > [Интерфейс IMath2D ](imath2d.md) > [IMath2D - методы ](imath2d_methods.md) MovePoint - Сместить точку | Scroll [ [ [ ](imath2d_nurbs.md "К следующему разделу")](imath2d_methods.md "На уровень выше")](imath2d_lineseg.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imath2d.md)

Синтаксис Automation:

BOOL MovePoint( double * X,

double * Y,

Angle,

double Len );

Синтаксис COM:

HRESULT MovePoint( double * X,

double * Y,

double Angle,

double Len,

BOOL * Result );

Входные параметры:

| X, Y | \- координаты точки, |
| --- | --- |
| Angle | \- угол смещения, |
| Len | \- расстояние смещения. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |