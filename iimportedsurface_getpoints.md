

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IImportedSurface ](iimportedsurface.md) > [IImportedSurface - методы ](iimportedsurface_methods.md) GetPoints - Получить массив всех точек | Scroll [ [ [ ](iimportedsurface_setpoint.md "К следующему разделу")](iimportedsurface_methods.md "На уровень выше")](iimportedsurface_getpoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iimportedsurface.md)

Синтаксис Automation:

VARIANT GetPoints( long * UPCount, long * VPCount );

Синтаксис COM:

HRESULT GetPoints( long * UPCount, long * VPCount, VARIANT * Result );

Возвращаемое значение:

Массив VT_ARRAY | VT_R8 точек поверхности

Выходные параметры:

| UPCount | \- количество точек по U, |
| --- | --- |
| VPCount | \- количество точек по V. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |