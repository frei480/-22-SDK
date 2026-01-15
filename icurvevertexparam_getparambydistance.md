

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс ICurveVertexParam ](icurvevertexparam.md) > [ICurveVertexParam - методы ](icurvevertexparam_methods.md) GetParamByDistance - Получить расстояние и радиус (для ломаной) или вес (для сплайна) | Scroll [ [ [ ](icurvevertexparam_getparamvertex.md "К следующему разделу")](icurvevertexparam_methods.md "На уровень выше")](icurvevertexparam_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icurvevertexparam.md)

Синтаксис Automation:

BOOL GetParamByDistance( double * Distance,

double * Value );

Синтаксис Automation:

HRESULT GetParamByDistance( [out] double * Distance,

[out] double * Value,

[out, retval] VARIANT_BOOL * PVal );

Выходные параметры:

| Distance | \- расстояние до предыдущей вершины, |
| --- | --- |
| value | \- радиус для точки ломаной и вес для сплайна. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Для вершины с индексом 0 расстояние выдается до вершины с индексом 1. Для остальных вершин расстояние выдается до вершины с индексом на 1 меньше, чем у данной вершины.

2\. Получить расстояние можно для любого типа построения.

3\. Установить расстояние можно, если тип построения ksLineBuildingType не равен ksLBTByPoint и не равен ksLBTByPoint3DParams.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |