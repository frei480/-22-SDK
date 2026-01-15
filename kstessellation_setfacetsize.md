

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая поверхность в трехмерном пространстве ](bz1748754.md) > [Интерфейсы ksSurface, ISurface ](kssurface.md) > [Триангуляция (аппроксимирующая поверхность грани), Интерфейсы ksTessellation, ITessellation ](kstessellation.md) > [ITessellation - методы ](kstessellation_methods.md) SetFacetSize - Изменить ограничение размера ребра для триангуляционной пластины | Scroll [ [ [ ](kstessellation_setneedparams.md "К следующему разделу")](kstessellation_methods.md "На уровень выше")](kstessellation_setfacetsag.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kstessellation.md)

Синтаксис Automation:

BOOL SetFacetSize (double sag);

Синтаксис COM:

BOOL SetFacetSize (double sag);

Входные параметры:

| sag | 0 | \- обычная триангуляция (для отображения), |
| --- | --- | --- |
| sag | >0 | \- триангуляция для прочностных расчетов. |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Триангуляционная сетка может быть построена с учетом нескольких параметров:

•Установить ограничение размера ребра для триангуляционной пластины [ksTessellation::SetFacetSize](kstessellation_setfacetsize.md).

•Установить ограничение прогиба поверхности триангуляционной пластины [ksTessellation::SetFacetSag](kstessellation_setfacetsag.md).

•Установить ограничение углового отклонения поверхности [ksTessellation::SetFacetAngle](kstessellation_setfacetangle.md).

Если ни один из параметров не задан (равны 0), возвращаются параметры рассчитанной в модели сетки.

2\. В Компас при расчете триангуляции ограничение размера ребра рассчитывается в зависимости от габаритов модели.

Получить значение рассчитанной величины ограничения размера ребра можно с помощью метода [IPart7::GetMaxSag](ipart7_getmaxsag.md).

3\. Рекомендуемое значение шага ребра для расчетов - до 2% от максимального значения габарита.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |