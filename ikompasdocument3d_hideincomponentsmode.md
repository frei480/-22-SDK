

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument ](ikompasdocument.md) > [IKompasDocument - методы ](ikompasdocument_methods.md) > [Интерфейс IKompasDocument3D ](ikompasdocument3d.md) > [IKompasDocument3D - свойства ](ikompasdocument3d_props.md) HideInComponentsMode - Режим скрытия вспомогательной геометрии в компонентах | Scroll [ [ [ ](ikompasdocument3d_perspective.md "К следующему разделу")](ikompasdocument3d_props.md "На уровень выше")](ikompasdocument3d_hideallthreads.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument3d.md)

Тип данных: BOOL

Синтаксис Automation:

| HideInComponentsMode = Object.HideInComponentsMode | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.HideInComponentsMode = HideInComponentsMode | Установить свойство ([* ](1.md)) |
| HideInComponentsMode = Object.GetHideInComponentsMode() | Получить свойство ([**](2.md)) |
| Object.SetHideInComponentsMode( HideInComponentsMode ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_HideInComponentsMode( &HideInComponentsMode ) | Получить свойство |
| --- | --- |
| Object.put_HideInComponentsMode( HideInComponentsMode ) | Установить свойство |
  
Примечание:

Флаг позволяет для сборки включить режим работы с флагами скрытия вспомогательной геометрии во вставках или в документе.

Если флаг включен, то свойства: [HideAllPlanes](ikompasdocument3d_hideallplanes.md), [HideAllAxis](ikompasdocument3d_hideallaxis.md), [HideAllSketches](ikompasdocument3d_hideallsketches.md), [HideAllPlaces](ikompasdocument3d_hideallplaces.md), [HideAllSurfaces](ikompasdocument3d_hideallsurfaces.md), [HideAllThreads](ikompasdocument3d_hideallthreads.md), [HideAllCurves](ikompasdocument3d_hideallcurves.md), [HideAllControlPoints](ikompasdocument3d_hideallcontrolpoints.md), [HideAllDimensions](ikompasdocument3d_hidealldimensions.md), [HideAllDesignations](ikompasdocument3d_hidealldesignations.md), [HideAllAuxiliaryGeom](ikompasdocument3d_hideallauxiliarygeom.md)

управляют признаками скрытия вспомогательной геометрии во вставках.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |