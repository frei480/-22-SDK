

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [IPart - методы ](kspart_methods.md) GetGabarit - Получить габарит | Scroll [ [ [ ](kspart_getmainbody.md "К следующему разделу")](kspart_methods.md "На уровень выше")](kspart_getfeature.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspart.md)

Синтаксис Automation:

BOOL GetGabarit( BOOL full

BOOL customizable

double * x1

double * y1,

double * z1,

double * x2,

double * y2,

double * z2 );

Синтаксис COM:

BOOL GetGabarit( BOOL full,

BOOL customizable

double * x1,

double * y1,

double * z1,

double * x2,

double * y2,

double * z2 );

Входные параметры:

| full | \- TRUE - полный, \- FALSE - только тела, |
| --- | --- |
| customizable | \- TRUE - с учетом настроек видимости, \- FALSE - без учета; при full == false игнорируется, |
| x1, y1, z1 | \- координаты первой точки габаритного параллелепипеда, |
| x2, y2, z2 | \- координаты второй точки габаритного параллелепипеда. |
  
Возвращаемое значение:

| TRUE | \- в случае успеха. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |