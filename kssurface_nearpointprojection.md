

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая поверхность в трехмерном пространстве ](bz1748754.md) > [Интерфейсы ksSurface, ISurface ](kssurface.md) > [ISurface - методы ](kssurface_methods.md) NearPointProjection - Получить ближайшую проекцию точки на поверхность | Scroll [ [ [ ](kssurface_tessellation.md "К следующему разделу")](kssurface_methods.md "На уровень выше")](kssurface_istorus.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kssurface.md)

Синтаксис Automation:

BOOL NearPointProjection (double x, double y, double z, double * u, double * v, BOOL ext);

Синтаксис COM:

BOOL NearPointProjection (double x, double y, double z, double * u, double * v, BOOL ext);

Входные параметры:

| x, y, z | \- координаты исходной пространственной точки, |
| --- | --- |
| ext | \- если проекция точки вне поверхности: \- TRUE проецировать на продолжение поверхности, \- FALSE найти ближайшую граничную точку поверхности. Если проекция точки внутри поверхности, значение этого параметра не учитывается. |
  
Выходные параметры:

| u, v | \- параметрические координаты точки на поверхности. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- если проекция точки попала на саму поверхность или если ext равен TRUE, |
| --- | --- |
| FALSE | \- если проекция точки не попала на саму поверхность. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |