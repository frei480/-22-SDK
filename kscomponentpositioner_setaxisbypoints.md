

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейс управления положением компонентов в сборке (Интерфейсы ksComponentPositioner, IComponentPositioner) ](kscomponentpositioner.md) > [IComponentPositioner - методы ](kscomponentpositioner_methods.md) SetAxisByPoints - Задать ось по точкам | Scroll [ [ [ ](kscomponentpositioner_setdragpoint.md "К следующему разделу")](kscomponentpositioner_methods.md "На уровень выше")](kscomponentpositioner_setaxis.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscomponentpositioner.md)

Синтаксис Automation:

BOOL SetAxisByPoints (double x1,

double y1,

double z1,

double x2,

double y2,

double z2);

Синтаксис COM:

BOOL SetAxisByPoints (double x1,

double y1,

double z1,

double x2,

double y2,

double z2);

Входные параметры:

| x1, y1, z1 | \- координаты первой точки оси, |
| --- | --- |
| x2, y2, z2 | \- координаты второй точки оси. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Координаты точек, задающих ось, должны быть определены относительно сборки.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |