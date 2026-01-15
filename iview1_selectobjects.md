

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IView1 ](iview1.md) > [IView1 - методы ](iview1_methods.md) SelectObjects - Отобрать объекты рамкой | Scroll [ [ [ ](iview1_transformangletosheet.md "К следующему разделу")](iview1_methods.md "На уровень выше")](iview1_isviewpointinbreakview.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iview1.md)

Синтаксис Automation:

VARIANT SelectObjects( ksRegionTypeEnum RegionType, double XMin, double YMin, double XMax, double YMax );

Синтаксис COM :

HRESULT SelectObjects( ksRegionTypeEnum RegionType, double XMin, double YMin, double XMax, double YMax, VARIANT * Result );

Возвращаемое значение:

| VARIANT | \- объект типа VARIANT на безопасный массив SAFEARRAY: VT_ARRAY | VT_DISPATCH. |
| --- | --- |
  
| RegionType | \- тип региона, |
| --- | --- |
| XMin | \- минимальная граница поиска по x, |
| YMin | \- минимальная граница поиска по y, |
| XMax | \- максимальная граница поиска по x, |
| YMax | \- максимальная граница поиска по y. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |