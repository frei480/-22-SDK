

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) > [Интерфейс ILineSegmentAndPointDimension ](ilinesegmentandpointdimension.md) > [ILineSegmentAndPointDimension - методы ](ilinesegmentandpointdimension_methods.md) GetBaseObjectPoint - Получить координаты точек размера | Scroll [ [ [ ](ilinesegmentandpointdimension_setbaseobject.md "К следующему разделу")](ilinesegmentandpointdimension_methods.md "На уровень выше")](ilinesegmentandpointdimension_getbaseobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilinesegmentandpointdimension.md)

Синтаксис Automation:

BOOL GetBaseObjectPoint( long PointIndex, double * X, double * Y );

Синтаксис COM :

HRESULT GetBaseObjectPoint( long PointIndex, double * X, double * Y, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| PointIndex | \- индекс точки базового объекта. |
| --- | --- |
  
Выходные параметры:

| X, Y | \- координаты точки. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |