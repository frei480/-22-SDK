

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Размеры ](bc2274179.md) > [Интерфейс ILineDimensions3D ](ilinedimensions3d.md) > [ILineDimensions3D - методы ](ilinedimensions3d_methods.md) Add - Добавить линейный размер в коллекцию | Scroll [ [ [ ](iradialdimensions3d.md "К следующему разделу")](ilinedimensions3d_methods.md "На уровень выше")](ilinedimensions3d_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilinedimensions3d.md)

Синтаксис Automation:

LPDISPATH Add( );

Синтаксис COM:

HRESULT Add( ksObj3dTypeEnum DimType, [out, retval] IBaseLineDimension3D** Result);

Входной параметр:

| DimType | \- тип объекта из перечисления [ksObj3dTypeEnum](obj3dtype.md). |
| --- | --- |
  
Возвращаемое значение:

|  | \- указатель на интерфейс линейного размера [IBaseLineDimension3D](ibaselinedimension3d.md). |
| --- | --- |
  
Примечание:

Для создания линейного размера от отрезка до точки нужно задать значение параметра DimType, равное o3d_baselineDimension3D.

Для создания линейного размера на плоскости нужно задать значение параметра DimType, равное o3d_lineDimension3D.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |