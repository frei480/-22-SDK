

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Эскиз ](bc2287727.md) > [Интерфейс ISketch ](isketch.md) > [ISketch - методы ](isketch_methods.md) GetPointProjectionToXY - Проекция точки на плоскость XY | Scroll [ [ [ ](isketch_getpoint3d.md "К следующему разделу")](isketch_methods.md "На уровень выше")](isketch_getloftpoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isketch.md)

Синтаксис Automation:

BOOL GetPointProjectionToXY( double XIn, double YIn, double ZIn, double * XOut, double * YOut );

Синтаксис COM:

HRESULT GetPointProjectionToXY( double XIn, double YIn, double ZIn, double * XOut, double * YOut, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| XIn, YIn, ZIn | \-- координаты 3D точки. |
| --- | --- |
  
Выходные параметры:

| XOut, YOut | \- координаты проекционной точки. |
| --- | --- |
  
Версия КОМПАС v22

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |