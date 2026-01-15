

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IImportedSurface ](iimportedsurface.md) > [IImportedSurface - методы ](iimportedsurface_methods.md) AddPointsSeries - Добавить ряд точек | Scroll [ [ [ ](iimportedsurface_beginpointsseries.md "К следующему разделу")](iimportedsurface_methods.md "На уровень выше")](iimportedsurface_addpoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iimportedsurface.md)

Синтаксис Automation:

BOOL AddPointsSeries( BOOL UV,

long IndexAt,

VARIANT arr );

Синтаксис COM:

HRESULT AddPointsSeries( BOOL UV,

long IndexAt,

VARIANT arr,

BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Возвращаемое значение:

| UV | \- TRUE - добавлять по U, FALSE - по V, |
| --- | --- |
| IndexAt | \- индекс, перед которым добавлять, |
| arr | \- массив VT_ARRAY | VT_R8 координат точек. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |