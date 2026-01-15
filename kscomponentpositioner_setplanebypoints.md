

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейс управления положением компонентов в сборке (Интерфейсы ksComponentPositioner, IComponentPositioner) ](kscomponentpositioner.md) > [IComponentPositioner - методы ](kscomponentpositioner_methods.md) SetPlaneByPoints - Задать плоскость по точкам | Scroll [ [ [ ](cb1714748.md "К следующему разделу")](kscomponentpositioner_methods.md "На уровень выше")](kscomponentpositioner_setplanebyplacement.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscomponentpositioner.md)

Синтаксис Automation:

BOOL SetPlaneByPoints (double x1,

double y1,

double z1,

double x2,

double y2,

double z2,

double x3,

double y3,

double z3);

Синтаксис COM:

BOOL SetPlaneByPoints (double x1,

double y1,

double z1,

double x2,

double y2,

double z2,

double x3,

double y3,

double z3);

Входные параметры:

| x1, y1, z1 | \- координаты первой точки на плоскости, |
| --- | --- |
| x2, y2, z2 | \- координаты второй точки на плоскости, |
| x3, y3, z3 | \- координаты третьей точки на плоскости. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Координаты точек, задающих плоскость, должны быть определены относительно сборки.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |