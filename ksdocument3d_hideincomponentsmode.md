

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - свойства ](ksdocument3d_properties.md) hideInComponentsMode - Режим скрытия вспомогательной геометрии в компонентах | Scroll [ [ [ ](ksdocument3d_hidelayoutgeometry.md "К следующему разделу")](ksdocument3d_properties.md "На уровень выше")](ksdocument3d_hideallthreads.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Тип данных: BOOL

Синтаксис:

| hideInComponentsMode = Object.hideInComponentsMode | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.hideInComponentsMode = hideInComponentsMode | Установить свойство ([* ](1.md)) |
| hideInComponentsMode = Object.GetHideInComponentsMode() | Получить свойство([**](2.md)) |
| Object.SetHideInComponentsMode(hideInComponentsMode ) | Установить свойство([**](2.md)) |
  
Примечание:

Флаг позволяет для сборки включить режим работы с флагами скрытия вспомогательной геометрии во вставках или в документе.

Если флаг включен, то свойства: [hideAllPlanes](ksdocument3d_hideallplanes.md), [hideAllAxis](ksdocument3d_hideallaxis.md), [hideAllSketches](ksdocument3d_hideallsketches.md), [hideAllPlaces,](ksdocument3d_hideallplaces.md) [hideAllSurfaces](ksdocument3d_hideallsurfaces.md), [hideAllThreads](ksdocument3d_hideallthreads.md), [hideAllCurves](ksdocument3d_hideallcurves.md), [hideAllControlPoints](ksdocument3d_hideallcontrolpoints.md), [hideAllDimensions](ksdocument3d_hidealldimensions.md), [hideAllDesignations](ksdocument3d_hidealldesignations.md), [hideAllAuxiliaryGeom](ksdocument3d_hideallauxiliarygeom.md) управляют признаками скрытия вспомогательной геометрии во вставках.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |