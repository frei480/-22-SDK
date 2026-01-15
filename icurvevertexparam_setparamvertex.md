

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс ICurveVertexParam ](icurvevertexparam.md) > [ICurveVertexParam - методы ](icurvevertexparam_methods.md) SetParamVertex - Установить параметры вершины | Scroll [ [ [ ](icurvevertexparam_update.md "К следующему разделу")](icurvevertexparam_methods.md "На уровень выше")](icurvevertexparam_setparambyvertex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icurvevertexparam.md)

Синтаксис Automation:

BOOL SetParamVertex( double x,

double y,

double z,

double value );

Синтаксис Automation:

HRESULT SetParamVertex( [in] double x,

[in] double y,

[in] double z,

[in] double value,

[out, retval] VARIANT_BOOL * PVal );

Входные параметры:

| x, y, z | \- пространственные координаты вершины, |
| --- | --- |
| value | \- радиус для точки ломаной и вес для сплайна. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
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