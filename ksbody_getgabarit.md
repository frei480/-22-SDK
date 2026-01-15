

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейс массива трехмерных тел (Интерфейсы ksBodyCollection, IBodyCollection) ](ksbodycollection.md) > [Трехмерное тело (Интерфейсы ksBody, Body) ](ksbody.md) > [IBody - методы ](ksbody_methods.md) GetGabarit - Получить габарит тела | Scroll [ [ [ ](ksbody_getintersectionfaceswithbody.md "К следующему разделу")](ksbody_methods.md "На уровень выше")](ksbody_getfeature.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksbody.md)

Синтаксис Automation:

BOOL GetGabarit (double *x1,

double *y1,

double *z1,

double * x2,

double *y2,

double *z2);

Синтаксис COM:

BOOL GetGabarit (double *x1,

double *y1,

double *z1,

double * x2,

double *y2,

double *z2);

Выходные параметры:

| x1, y1, z1 | \- координаты первой вершины габаритного куба, |
| --- | --- |
| x2, y2, z2 | \- координаты второй вершины габаритного куба. |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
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