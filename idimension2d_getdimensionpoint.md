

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Контейнер ](bb2347717.md) > [Интерфейс IDimension2D ](idimension2d.md) > [IDimension2D - методы ](idimension2d_methods.md) GetDimensionPoint - Получить координаты точек размера | Scroll [ [ [ ](idimension2d_gettextposition.md "К следующему разделу")](idimension2d_methods.md "На уровень выше")](idimension2d_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idimension2d.md)

Синтаксис Automation:

BOOL GetDimensionPoint( ksDimensionPointEnum DimensionPoint, long PointIndex, double * X, double * Y );

Синтаксис COM :

HRESULT GetDimensionPoint( ksDimensionPointEnum DimensionPoint, long PointIndex, double * X, double * Y, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| DimensionPoint | \- тип точки из перечисления [ksDimensionPointEnum](ksdimensionpointenum.md), |
| --- | --- |
| PointIndex | \- координаты точки. |
  
Выходные параметры:

| X,Y | \- координаты точки. |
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