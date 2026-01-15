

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Обозначения ](bc2275772.md) > [Интерфейс IDesignation3D ](idesignation3d.md) > [IDesignation3D - методы ](idesignation3d_methods.md) GetDesignationPoint - Получить координаты точек размера | Scroll [ [ [ ](ibases3d.md "К следующему разделу")](idesignation3d_methods.md "На уровень выше")](idesignation3d_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idesignation3d.md)

Синтаксис Automation:

BOOL GetDesignationPoint( ksDesignationPointEnum DimensionPoint, long PointIndex, double * X, double * Y, double * Z );

Синтаксис COM:

HRESULT GetDesignationPoint( ksDesignationPointEnum DimensionPoint, long PointIndex, double * X, double * Y, double * Z, BOOL * Result );

Входные параметры:

| DimensionPoint | \- тип точки из перечисления [ksDesignationPointEnum,](ksdesignationpointenum.md) |
| --- | --- |
| PointIndex | \- индекс точки. |
  
Выходные параметры:

| X, Y, Z | \- координаты точки. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |