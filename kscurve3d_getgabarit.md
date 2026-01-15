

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая кривая в трехмерном пространстве (Интерфейсы ksCurve3D, ICurve3D) ](kscurve3d.md) > [ICurve3D - методы ](kscurve3d_methods.md) GetGabarit - Получить габаритный параллелепипед кривой | Scroll [ [ [ ](kscurve3d_getlength.md "К следующему разделу")](kscurve3d_methods.md "На уровень выше")](kscurve3d_getderivativettt.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscurve3d.md)

Синтаксис Automation:

BOOL GetGabarit (double * x1,

double *y1,

double *z1,

double * x2,

double *y2,

double *z2);

Синтаксис COM:

BOOL GetGabarit (double * x1,

double *y1,

double *z1,

double * x2,

double *y2,

double *z2);

Выходные параметры:

| x1, y1, z1, x2, y2, z2 | \- координаты вершин габаритного параллелепипеда. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Координаты вершин параллелепипеда возвращаются в системе координат компонента.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |