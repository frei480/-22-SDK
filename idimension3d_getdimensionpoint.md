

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Размеры ](bc2274179.md) > [Интерфейс IDimension3D ](idimension3d.md) > [IDimension3D - методы ](idimension3d_methods.md) GetDimensionPoint - Получить координаты точек размера | Scroll [ [ [ ](idimension3d_gettextposition.md "К следующему разделу")](idimension3d_methods.md "На уровень выше")](idimension3d_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idimension3d.md)

Синтаксис Automation:

BOOL GetDimensionPoint( ksDimensionPointEnum DimensionPoint, long PointIndex, double * X, double * Y, double * Z );

Синтаксис COM :

HRESULT GetDimensionPoint( ksDimensionPointEnum DimensionPoint, long PointIndex, double * X, double * Y, double * Z, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| DimensionPoint | \- тип точки из перечисления [ksDimensionPointEnum](ksdimensionpointenum.md), |
| --- | --- |
| PointIndex | \- координаты точки. |
  
Выходные параметры:

| X,Y, Z | \- координаты точки. |
| --- | --- |
  
Версия Компас v21

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |