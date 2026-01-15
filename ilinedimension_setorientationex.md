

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) > [Интерфейс ILineDimension ](ilinedimension.md) > [ILineDimension - методы](ilinedimension_methods.md) SetOrientationEx - Установить тип ориентации линейного размера с учетом системы координат | Scroll [ [ [ ](ilinesegmentandpointdimension.md "К следующему разделу")](ilinedimension_methods.md "На уровень выше")](ilinedimension_getorientationex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilinedimension.md)

Синтаксис Automation:

BOOL SetOrientationEx( ILocalCoordinateSystem2D * CoordinateSystem, ksLineDimensionOrientationEnum Value );

Синтаксис COM :

HRESULT SetOrientationEx( ILocalCoordinateSystem2D * CoordinateSystem, ksLineDimensionOrientationEnum Value, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| CoordinateSystem | \- система координат [ILocalCoordinateSystem2D](ilocalcoordinatesystem2d.md). |
| --- | --- |
| Value | \- тип ориентации линейного размера из перечисления [ksLineDimensionOrientationEnum](kslinedimensionorientationenum.md). |
  
Версия КОМПАС v22

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |