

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IImportedSurface ](iimportedsurface.md) > [IImportedSurface - методы ](iimportedsurface_methods.md) AddPoint - Добавить точку в создаваемый ряд | Scroll [ [ [ ](iimportedsurface_addpointsseries.md "К следующему разделу")](iimportedsurface_methods.md "На уровень выше")](iimportedsurface_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iimportedsurface.md)

Синтаксис Automation:

BOOL AddPoint( double X,

double Y,

double Z );

Синтаксис COM:

HRESULT AddPoint( double X,

double Y,

double Z,

BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| X, Y, Z | \- координаты точки. |
| --- | --- |
  
Примечание:

Метод должен вызываться между вызовами методов [IImportedSurface::BeginPointsSeries](iimportedsurface_beginpointsseries.md) и [IImportedSurface::EndPointsSeries](iimportedsurface_endpointsseries.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |